<div align="center">

# ⚡ Linux Adaptive Optimization Engine

### **LAO**

**Diagnóstico honesto, ajuste runtime conservador e rollback verificável para Linux.**

Inventário real de hardware e kernel em `/sys` e `/proc` — sem presumir suporte pelo nome da CPU, da GPU ou da distribuição, sem instalar pacotes e sem escrever nada que o próprio kernel não tenha anunciado.

[![Version](https://img.shields.io/badge/version-1.4.0--alpha11-orange?style=for-the-badge)](CHANGELOG.md)
[![Bash](https://img.shields.io/badge/Bash-4.4%2B-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)](#requisitos)
[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Linux-lightgrey?style=for-the-badge&logo=linux&logoColor=black)](#compatibilidade)
[![Status](https://img.shields.io/badge/status-alpha-yellow?style=for-the-badge)](#testes)

</div>

> [!WARNING]
> **Versão alpha — leia antes de aplicar em produção.**
> A `1.4.0-alpha11` corrige a gramática da política AppArmor própria, fecha a escrita confinada no estado de rollback de segurança/firewall, protege backups contra symlinks, faz `lao-confined` falhar fechado sem inventário verificável e corrige PSI decimal no RAM Ultra Optimizer. A política passou no parser AppArmor 4.1.0, mas esta rodada **não** teve LSM AppArmor ativo nem VM: confinamento real, eventos `DENIED` e compatibilidade por distribuição ainda não estão certificados.
> Detalhes: [`SECURITY-GAUNTLET-1.4.0-alpha11.md`](docs/SECURITY-GAUNTLET-1.4.0-alpha11.md) · [`APPARMOR-POLICY-AUDIT-1.4.0-alpha11.md`](docs/APPARMOR-POLICY-AUDIT-1.4.0-alpha11.md) · [Limitações conhecidas](docs/KNOWN-LIMITATIONS.md)

---

<a id="indice"></a>

## 📑 Índice

- [Início rápido](#inicio-rapido)
- [O que é o LAO](#o-que-e)
- [Funcionalidades](#funcionalidades)
- [Arquitetura](#arquitetura)
- [Requisitos](#requisitos)
- [Instalação e primeiro diagnóstico](#instalacao)
- [Guia de uso](#guia-de-uso)
  - [Perfis de CPU](#perfis-cpu)
  - [Controles manuais](#controles-manuais)
  - [LAO Laptop](#laptop)
  - [RAM Ultra Optimizer](#ram)
  - [Ultra Security e AppArmor](#ultra-security)
  - [Kernel Builder](#kernel-builder)
  - [Benchmark](#benchmark)
- [Referência rápida da CLI](#referencia-cli)
- [Configuração e estado](#configuracao)
- [Segurança e rollback](#seguranca-rollback)
- [Compatibilidade](#compatibilidade)
- [Solução de problemas](#troubleshooting)
- [Testes](#testes)
- [Estrutura do projeto](#estrutura)
- [Desinstalação](#desinstalacao)
- [Documentação adicional](#documentacao)
- [Contribuição](#contribuicao)
- [Licença](#licenca)

---

<a id="inicio-rapido"></a>

## 🚀 Início rápido

Diagnóstico somente leitura — **não altera nada no sistema**:

```bash
unzip linux-adaptive-optimization-1.4.0-alpha11.zip
cd linux-adaptive-optimization-1.4.0-alpha11
chmod +x lao lao-confined tests/run.sh tests/audit.sh tests/apparmor-vm-check.sh

./lao --version     # Linux Adaptive Optimization Engine 1.4.0-alpha11
./lao --help
./lao --analyze     # inventário completo (alias: --analyse)
```

Simule antes de aplicar qualquer coisa:

```bash
sudo ./lao --dry-run --optimize --profile balanced
```

Só depois de revisar o plano, aplique como root e reverta quando quiser:

```bash
sudo ./lao --optimize --profile balanced
sudo ./lao --rollback   # restaura apenas se o valor atual ainda for o do LAO
```

> O LAO é portátil: extrair, dar permissão de execução e usar a partir do próprio diretório. Não há instalador de sistema, e ele **nunca** instala pacotes, drivers ou kernels.

---

<a id="o-que-e"></a>

## 🎯 O que é o LAO

O **Linux Adaptive Optimization Engine (LAO)** é um mecanismo modular em GNU Bash para **inventário, diagnóstico e ajuste runtime conservador** de Linux.

A maioria das ferramentas de "otimização" presume: CPU Intel aceita X, GPU Y aceita Z, distribuição A se comporta como B. O LAO parte do princípio oposto:

- Só propõe valores que o **próprio kernel anunciou** para aquela política/dispositivo (`scaling_available_governors`, lista de EPP, schedulers disponíveis, algoritmos TCP registrados…).
- CPU/GPU/distribuição pelo nome **não** são prova de suporte a um recurso específico.
- Toda escrita é **runtime**, precedida de registro e seguida de verificação — e o rollback preserva alterações feitas por terceiros.
- Ferramenta opcional ausente significa campo "não verificado", nunca instalação automática.

**Para quem é:** quem administra desktop/notebook/servidor Linux e quer saber *o que a máquina realmente expõe* antes de mexer em governor, EPP, VM, scheduler, energia, firewall ou AppArmor — com plano visível (`--dry-run`) e caminho de volta.

---

<a id="funcionalidades"></a>

## ✨ Funcionalidades

### Subsistemas

| Subsistema | O que faz | Escrita |
|---|---|---|
| **CPU** | Governor CPUFreq + EPP por perfil, validados contra a lista do driver; respeita `tlp`, `tuned`, `auto-cpufreq`, `power-profiles-daemon`, `cpupower` etc. | Runtime condicional |
| **Laptop** | Baseline AC/bateria a partir de `/sys/class/power_supply`: EPP, `platform_profile`, ASPM, SATA, dGPU/USB runtime PM, boost/áudio HDA opt-in | Runtime adaptativo |
| **RAM Ultra Optimizer** | Classifica pressão (PSI, `MemAvailable`, swap, ZRAM/Zswap, THP, NUMA, cgroup v2) e aplica política conservadora a 4 sysctls VM allowlisted | Runtime condicional |
| **Memória / Armazenamento / Rede** | `swappiness`, `vfs_cache_pressure`, `dirty_*`, scheduler de I/O por dispositivo, congestion control TCP — sempre valor explícito do usuário | Manual/rastreado |
| **Ultra Security** | Hardening de sysctls allowlisted, adaptadores limitados UFW/firewalld/nftables, drop-in systemd opt-in, `restorecon` SELinux pontual, `nodev,nosuid` em mounts temporários dedicados | Opt-in/confirmado |
| **AppArmor Manager** | Auditoria, inventário, validação (`apparmor_parser`), load/reload/unload e modo enforce/complain de políticas existentes, com rollback por hash | Explícito |
| **AppArmor Self-Policy** | Perfis próprios `lao` (diagnóstico) e `lao-admin` (operações allowlisted) + lançador `lao-confined` via `aa-exec` — sem `CAP_MAC_ADMIN`, sem escrita no securityfs | Opcional |
| **Kernel Builder** | Prepara (`olddefconfig` em diretório `O=` separado) e compila árvore local de fontes, com fingerprint SHA-256 da árvore | Local, sem instalar |
| **Benchmark** | CPU com `sysbench` já instalado: média, min, máx, desvio e CV; avisa se a carga prévia contamina a comparação | Somente leitura |
| **Diagnóstico** | Kernel, GPU/DRM/Mesa/Vulkan/VA-API, serviços, desktop, boot, rede, storage/SMART — inventário best-effort | Somente leitura |

### Diferenciais

- 🧾 **Jornal antes da escrita** — intenção registrada e sincronizada (`sync -f`) em `/var/lib/lao/changes.tsv` (root `0600`, diretório `0700`) antes de cada mutação
- ↩️ **Rollback que não atropela terceiros** — só restaura se o valor atual ainda coincidir com o que o LAO escreveu; divergência externa é preservada
- 🔍 **Dry-run honesto** — mostra o plano sem escrever estado; ações sem semântica de simulação (rollback, build, benchmark) são recusadas com `--dry-run`
- 🛡️ **Allowlist fechada** — caminhos, módulos e valores permitidos são enumerados no código; symlink, dot-segment e caminho adulterado são rejeitados
- ⚔️ **Conflitos declarados** — gerenciador de energia concorrente bloqueia a escrita em vez de disputar o controle (salvo `--laptop-force`)
- 🧪 **Suíte com interfaces simuladas** — `tests/run.sh` + `tests/audit.sh` cobrem detecção, journal/rollback, Laptop, RAM, Ultra Security e AppArmor Manager sem tocar no host

```text
┌─────────────────────────────────────────────────────────────────┐
│  ./lao --analyze          ← somente leitura, usuário comum      │
│  ./lao --dry-run --optimize … ← plano, nenhuma escrita          │
│  sudo ./lao --optimize …  ← journal → escrita → verificação     │
│  sudo ./lao --rollback    ← restaura só o que ainda é do LAO    │
└─────────────────────────────────────────────────────────────────┘
```

---

<a id="arquitetura"></a>

## 🏗️ Arquitetura

```mermaid
flowchart TD
    A["CLI: ./lao / ./lao-confined"] --> B["Descoberta<br/>os-release, kernel, virt, CPU, RAM, GPU"]
    B --> C["Inventário de capacidades<br/>/sys, /proc, ferramentas presentes"]
    C --> D["Decisão por módulo<br/>só valores anunciados pelo kernel"]
    D --> E{"--dry-run?"}
    E -- sim --> F["Plano exibido<br/>nenhum estado gravado"]
    E -- não --> G["Journal prévio<br/>/var/lib/lao/changes.tsv + sync"]
    G --> H["Escrita runtime<br/>interface allowlisted"]
    H --> I["Leitura de verificação"]
    I --> J["Rollback condicional<br/>preserva edição externa"]
    D -.-> K["Kernel Builder<br/>árvore local, diretório O=, sem instalar"]
    D -.-> L["Ultra Security / AppArmor<br/>opt-in explícito + confirmação"]
```

**Pipeline operacional**

1. Descoberta de distribuição (`ID`/`ID_LIKE`), kernel, virtualização, CPU, memória, GPU e dispositivos
2. Inventário de interfaces e capacidades realmente expostas
3. Diagnóstico por módulo (`--module`)
4. Seleção de alvos do perfil (inclui baseline AC/bateria do motor Laptop)
5. Verificação de compatibilidade e de controladores concorrentes
6. Dry-run **ou** gravação prévia da intenção no journal
7. Escrita runtime, leitura de verificação e log
8. Rollback condicional, preservando alterações externas

**Contrato para novos controles com escrita** (ver [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)): caminho fixo revisado ou identificador estritamente validado sob raiz allowlisted → validar estado atual e valores anunciados → journal antes da primeira escrita → verificar após escrever → rollback parser-aware quando a interface retorna texto estruturado → testes com interfaces falsas, entrada inválida, conflito e rollback.

> ⚠️ O jornal **não** é compare-and-swap: sysfs/procfs não oferecem escrita condicional atômica em todos os atributos. Permanece uma janela estreita de corrida entre a última leitura e a escrita — mitigada pela allowlist e pelo journal root-owned, não eliminada.

---

<a id="requisitos"></a>

## 📋 Requisitos

**Obrigatórios**

- Linux com **Bash 4.4+**
- Utilitários GNU comuns: `awk`, `sed`, `grep`, `base64`, `date`, `uname`, `getconf`, `stat`, `sync`, `mktemp`, `df`, `find`
- `/proc` e `/sys` montados para inventário completo

**Opcionais** — detectados somente quando já instalados; o LAO nunca os instala:

| Área | Ferramentas |
|---|---|
| Hardware | `lscpu`, `lspci`, `lsusb`, `dmidecode`, `sensors`, `smartctl`, `nvme` |
| Memória/storage | `free`, `swapon`, `zramctl`, `lsblk`, `findmnt`, `fstrim` |
| Gráficos | `glxinfo`, `vulkaninfo`, `vainfo`, `nvidia-smi` |
| Rede | `ip`, `iw`, `tc`, `ethtool` |
| Sistema | `systemctl`, `systemd-analyze`, `systemd-detect-virt`, `mokutil`, `firewall-cmd`, `ufw` |
| Benchmark | `sysbench` |
| Kernel build | `make`, GCC ou Clang, `bc`, `flex`, `bison`, `perl`, `python3`, `sha256sum` (+ `pahole` quando a config exigir BTF) |
| AppArmor | `apparmor_parser`, `aa-exec`, `aa-status` (para a Self-Policy) |

---

<a id="instalacao"></a>

## 📦 Instalação e primeiro diagnóstico

Não há instalador de sistema nem serviço instalado automaticamente. Extraia e execute a partir do diretório:

```bash
unzip linux-adaptive-optimization-1.4.0-alpha11.zip
cd linux-adaptive-optimization-1.4.0-alpha11
chmod +x lao lao-confined tests/run.sh tests/audit.sh tests/apparmor-vm-check.sh

./lao --help
./lao --analyze        # ou --analyse
./lao --list-modules
```

O diagnóstico roda como usuário comum. Sem ferramenta opcional ou sem acesso ao hardware, o campo correspondente aparece como indisponível/não verificado — nada é instalado por baixo dos panos.

Estado e logs de execuções privilegiadas ficam em `/var/lib/lao/` (`changes.tsv`, `logs/`). Relatórios `--report` vão para `${XDG_STATE_HOME:-$HOME/.local/state}/lao/reports/`.

---

<a id="guia-de-uso"></a>

## 🧭 Guia de uso

### Diagnóstico

```bash
./lao --analyze                          # completo, somente leitura
./lao --module cpu                       # subsistema isolado
./lao --module ram
./lao --module laptop
./lao --report                           # TXT em ~/.local/state/lao/reports/
./lao --list-modules                     # módulos + estado de implementação
./lao --laptop-status
./lao --security-diagnose
./lao --apparmor-audit
./lao --apparmor-list
```

<a id="perfis-cpu"></a>

### Perfis de CPU (governor/EPP)

| Perfil | Governor solicitado | EPP solicitado, se anunciado |
|---|---|---|
| `balanced` | `schedutil` | `balance_performance`, senão `balance_power` |
| `performance` | `performance` | `performance` |
| `maximum` | `performance` | `performance` |
| `gaming` | `performance` | `performance` |
| `low-latency` | `performance` | `performance` |
| `power-saving` | `powersave` | `power`, senão `balance_power` |
| `laptop` / `adaptive-laptop` / `notebook` | — (motor AC/bateria próprio) | — |
| `custom` | somente `--governor NOME` | somente `--epp NOME` |

```bash
sudo ./lao --dry-run --optimize --profile gaming
sudo ./lao --optimize --profile balanced
sudo ./lao --optimize --module cpu --profile performance
sudo ./lao --dry-run --optimize --profile custom --governor schedutil --epp balance_performance
```

Limites importantes:

- `balanced` **não** força governor alternativo se `schedutil` não existir; `custom` sem `--governor`/`--epp` não modifica nada
- EPP nunca é inferido do fabricante — só quando o atributo existe e aceita o valor da lista do driver
- Com `power-profiles-daemon`, `tuned`, `tlp`, `auto-cpufreq`, `cpupower`, `laptop-mode` ou controlador TUXEDO ativo, o LAO pula as escritas de CPU em vez de disputar
- Alteração é **runtime**: outro daemon ou reboot pode redefini-la. Boost, tensão, frequências mín/máx, SMT, C-states, afinidade e mitigadores não são tocados

<a id="controles-manuais"></a>

### Controles manuais de memória, storage e rede

Sempre explícitos, validados contra a interface real, com rollback. Nenhum valor é inferido por perfil genérico.

| Opção | Interface | Validação |
|---|---|---|
| `--vm-swappiness N` | `/proc/sys/vm/swappiness` | inteiro `0–200` |
| `--vm-vfs-cache-pressure N` | `/proc/sys/vm/vfs_cache_pressure` | inteiro `0–1000` |
| `--vm-dirty-ratio N` | `/proc/sys/vm/dirty_ratio` | inteiro `0–100`, `>=` background final |
| `--vm-dirty-background-ratio N` | `/proc/sys/vm/dirty_background_ratio` | inteiro `0–100`, `<=` dirty ratio final |
| `--device DEV --io-scheduler NOME` | `/sys/block/DEV/queue/scheduler` | dispositivo e nome exato anunciados; por dispositivo |
| `--tcp-congestion-control NOME` | `/proc/sys/net/ipv4/tcp_congestion_control` | nome em `tcp_available_congestion_control`; afeta conexões novas |

```bash
sudo ./lao --dry-run --optimize --vm-swappiness 80
sudo ./lao --dry-run --optimize --device nvme0n1 --io-scheduler none
sudo ./lao --dry-run --optimize --tcp-congestion-control bbr
# combináveis numa execução; remova --dry-run para aplicar
sudo ./lao --optimize --vm-swappiness 80 --device nvme0n1 --io-scheduler none
```

<a id="laptop"></a>

### LAO Laptop — motor adaptativo AC/bateria

Lê a fonte real em `/sys/class/power_supply` (ignora bateria periférica `scope=Device` e `present=0`) e escolhe o baseline. Sem fonte confiável, **não escreve nada**.

| Controle | Em AC | Em bateria |
|---|---|---|
| CPU EPP | `performance`, senão `balance_performance` | classe de carga: `power` / `balance_power` / `balance_performance` |
| ACPI `platform_profile` | `performance` → `balanced-performance` → `balanced` | `low-power` (ocioso), `quiet`/`balanced` (moderado), `balanced` (intenso) |
| PCIe ASPM | `default`, senão `performance` | `powersave` (nunca `powersupersave`) |
| SATA link power | `max_performance` | `med_power_with_dipm`, fallback `medium_power` (nunca `min_power`) |
| GPU dedicada (`boot_vga=0`) | runtime PM preservado | `power/control=auto` quando ociosa |
| USB autosuspend | preservado | `auto`, excluindo HID, hubs, áudio, vídeo e wireless |
| Boost / áudio HDA | reativado / `power_save=0` se opt-in | só com `--laptop-turbo-battery off` / `--laptop-audio-powersave` |

Classificador adaptativo (só EPP + platform_profile em bateria): `loadavg` + PSI de CPU, intervalo de 15 s, histerese de 3 amostras intensas / 6 ociosas / 2 moderadas. Com EPP presente, o governor é preservado; sem EPP, há fallback conservador.

```bash
./lao --laptop-status
sudo ./lao --dry-run --laptop-apply
sudo ./lao --laptop-apply
sudo ./lao --laptop-watch            # foreground; mantém lock global + lock Laptop
sudo ./lao --rollback-module laptop
sudo ./lao --dry-run --optimize --profile laptop

# opt-outs: --laptop-no-adaptive  --laptop-no-aspm  --laptop-no-sata  --laptop-no-usb
# opt-ins:  --laptop-turbo-battery off   --laptop-audio-powersave
# disputa:  --laptop-force (permite contender com power-manager; não torna seguro)
```

`tlp`/`tuned`/`auto-cpufreq`/`laptop-mode`/daemon de fabricante bloqueiam tudo; `power-profiles-daemon`/`cpupower` bloqueiam CPU/plataforma. Sem alteração de brilho, refresh, Wi-Fi power save, curva de ventoinha, trip points, tensão, clocks ou cmdline. Detalhes: [`docs/LAPTOP.md`](docs/LAPTOP.md)

<a id="ram"></a>

### LAO RAM Ultra Optimizer

Inventário profundo (`meminfo`, `vmstat`, PSI, swap, ZRAM `mm_stat`, Zswap, THP, `buddyinfo`, NUMA, cgroup v2 `memory.*`) → cenário `abundant` · `moderate` · `pressured` · `burst` · `idle` · `critical` → política por perfil sobre **apenas** 4 sysctls VM.

```bash
./lao --module ram
sudo ./lao --dry-run --optimize --module ram --profile balanced
sudo ./lao --ram-watch --profile laptop     # foreground, opt-in, sem serviço systemd
sudo ./lao --rollback-module ram
```

Princípio explícito do módulo: **menos RAM usada não significa mais desempenho** — page cache recuperável é recurso útil. ZRAM, Zswap, swap, THP, compactação, overcommit, `min_free_kbytes`, cgroups e `oom_score_adj` são **somente diagnóstico/recomendação** nesta versão: nada é criado, redimensionado ou desativado automaticamente. `tuned` ativo bloqueia as escritas VM. Detalhes: [`docs/RAM.md`](docs/RAM.md) · [`docs/RAM-BENCHMARK.md`](docs/RAM-BENCHMARK.md)

<a id="ultra-security"></a>

### LAO Ultra Security + AppArmor

```bash
# Auditoria (somente leitura)
./lao --security-diagnose
./lao --apparmor-audit
./lao --apparmor-list

# Hardening runtime de sysctls allowlisted
sudo ./lao --dry-run --ultra-security
sudo ./lao --ultra-security
sudo ./lao --ultra-security --security-persist   # drop-in próprio, sem sobrescrever existente

# Modo custom: somente sysctl allowlisted que não enfraqueça o mínimo do LAO
sudo ./lao --security-custom \
  --security-setting kernel.randomize_va_space=2 \
  --security-setting kernel.dmesg_restrict=1

# Adaptadores limitados (backend já ativo; recusado em sessão SSH)
sudo ./lao --ultra-firewall --confirm-firewall
sudo ./lao --security-harden-unit example.service --confirm-unit-hardening
sudo ./lao --security-rollback-units
sudo ./lao --security-selinux-restorecon /var/www/html --confirm-selinux
sudo ./lao --security-harden-mount /tmp --confirm-mount-hardening

# AppArmor Manager: política existente e confiável, validada pelo parser real
sudo ./lao --apparmor-load /etc/apparmor.d/usr.bin.exemplo --confirm-apparmor
sudo ./lao --apparmor-enforce /usr/bin/exemplo --confirm-apparmor
sudo ./lao --apparmor-rollback
sudo ./lao --security-rollback
```

Escopo honesto do Ultra Security: sem seccomp global, sem remoção arbitrária de capabilities, sem injeção de regras em ruleset nftables de terceiros (nftables só com ruleset vazio e sem dono), iptables somente diagnóstico, SELinux intacto no Fedora. Guia completo: [`docs/ULTRA-SECURITY-2.0-ALPHA1.md`](docs/ULTRA-SECURITY-2.0-ALPHA1.md) · [`docs/APPARMOR-MANAGER.md`](docs/APPARMOR-MANAGER.md)

#### AppArmor Self-Policy (`lao` / `lao-admin`) — alpha11

Política própria em [`profiles/apparmor/lao-self.apparmor.in`](profiles/apparmor/lao-self.apparmor.in), renderizada para `/etc/apparmor.d/lao` com o caminho canônico da cópia do LAO. Perfis intencionalmente *unattached*, acionados via `aa-exec` pelo lançador `lao-confined` (independente de onde o ZIP foi extraído).

```bash
./lao --apparmor-self-status
sudo ./lao --apparmor-self-install --confirm-apparmor   # exige AppArmor ativo + parser + aa-exec + root

./lao-confined --analyse                               # perfil lao: diagnóstico
sudo ./lao-confined --admin --security-custom \
  --security-setting kernel.randomize_va_space=2       # perfil lao-admin: só allowlist

sudo ./lao --apparmor-self-rollback                    # remove só a política própria inalterada
```

- `lao-admin` **não** recebe `CAP_MAC_ADMIN` nem escrita em `.load`/`.replace`/`.remove` do securityfs: o processo confinado não descarrega nem substitui a própria política
- THP, Zswap, compaction, `min_free_kbytes` e `/etc/sysctl.d` ficam fora da escrita confinada; persistência é operação root fora do perfil
- Firewall, systemd/D-Bus, SELinux e mounts executam-se **fora** do lançador confinado
- Instalação recusa caminho ocupado/symlink/dir gravável por grupo/outros; rollback valida hash/modos e recusa remover política editada externamente
- Parser válido **não** prova confinamento: é preciso kernel com AppArmor ativo, perfil em `enforce` e logs `DENIED` correlacionados (ver `tests/apparmor-vm-check.sh`)
- Não é fronteira contra root deliberadamente hostil — reduz a superfície do processo LAO confinado

Atualizando da alpha10: faça `--apparmor-self-rollback` usando a árvore alpha10 original antes de instalar a alpha11; não sobrescreva `/etc/apparmor.d/lao` manualmente.

<a id="kernel-builder"></a>

### Kernel Builder

Usa **somente** árvore local indicada; nunca baixa fontes. Não instala kernel, pacote, initramfs ou bootloader.

```bash
# Preparar (usuário comum — o builder recusa root: make executa código da árvore)
./lao --kernel-builder --kernel-source "$HOME/src/linux"

# Compilar preparação (consentimento explícito)
./lao --kernel-build --kernel-source "$HOME/src/linux" --confirm-kernel-build --jobs 4
```

A preparação calcula fingerprint SHA-256 da árvore (conteúdo, modos e destinos de symlink; exclui `.git`), escolhe a config-base sem usar `localmodconfig`, preserva `.config.baseline`, roda `make O=<build-dir> olddefconfig` em diretório separado e gera `.config.diff` + plano. Qualquer mudança na árvore depois da preparação exige preparar de novo. A compilação exige dependências presentes e 15 GiB livres como limiar conservador; `--jobs` padrão considera CPU/RAM/cgroup. Não verifica assinaturas upstream — use apenas fontes confiáveis e verificadas.

<a id="benchmark"></a>

### Benchmark de CPU

```bash
./lao --benchmark --benchmark-runs 3 --benchmark-seconds 5
```

Requer `sysbench` já instalado (ausente = benchmark ignorado, nada instalado). Faixas: 1–10 amostras, 3–60 s/amostra, threads limitadas por cota de cgroup. Se a carga de 1 min estiver alta, o LAO avisa que a comparação pode estar contaminada. Sem testes de disco/rede e sem alegação de ganho: compare sob mesma temperatura, versão, governor/EPP, threads, plano de energia e carga de fundo.

---

<a id="referencia-cli"></a>

## ⌨️ Referência rápida da CLI

Fonte autoritativa: `./lao --help` (sempre confira nela — esta tabela é um atalho).

| Grupo | Comandos |
|---|---|
| Diagnóstico | `--analyze`/`--analyse` · `--report` · `--module NOME` · `--list-modules` · `--version` |
| Otimização | `--optimize --profile PERFIL` · `--dry-run --optimize …` · `--governor/--epp` (só `custom`) |
| Manual | `--vm-swappiness` · `--vm-vfs-cache-pressure` · `--vm-dirty-ratio` · `--vm-dirty-background-ratio` · `--device`+`--io-scheduler` · `--tcp-congestion-control` |
| Laptop | `--laptop-status` · `--laptop-apply` · `--laptop-watch` · `--laptop-rollback` + opt-outs/opt-ins `--laptop-*` |
| RAM | `--module ram` · `--optimize --module ram` · `--ram-watch --profile …` |
| Rollback | `--rollback` · `--rollback-module cpu\|memory\|ram\|storage\|network\|laptop\|security` |
| Segurança | `--security-diagnose` · `--ultra-security` · `--security-custom --security-setting K=V` (repetível) · `--ultra-firewall --confirm-firewall` · `--security-persist` · `--security-rollback` |
| AppArmor | `--apparmor-audit/list/load/reload/unload/enforce/complain/enable-service/rollback` · `--apparmor-self-install/status/rollback` · `--confirm-apparmor` |
| Outros | `--security-harden-unit` · `--security-rollback-units` · `--security-selinux-restorecon` · `--security-harden-mount` · `--kernel-builder/--kernel-build --kernel-source DIR [--confirm-kernel-build] [--jobs N]` · `--benchmark [--benchmark-runs N] [--benchmark-seconds N]` |

Regras da CLI (validadas antes de qualquer ação privilegiada): ações são mutuamente exclusivas (uma por execução); `--module` não combina com rollback global nem com controles de outro subsistema; modificador sem a ação correspondente é rejeitado (`--profile` sem `--optimize`/`--ram-watch`/ação Laptop-RAM compatível, `--laptop-*` sem ação Laptop, `--governor` fora de `custom`, etc.); `--dry-run` é recusado com rollback, kernel-builder/build e benchmark.

---

<a id="configuracao"></a>

## ⚙️ Configuração e estado

`config/default.conf` é **documentação declarativa da política** (governors/EPP por perfil, baselines do Laptop, hipóteses do RAM, flags `AUTO_*=false`); os padrões em runtime vivem no motor Bash (`lib/*.sh`). Valores `AUTO_INSTALL_DEPENDENCIES`, `AUTO_KERNEL_INSTALL`, `AUTO_BOOTLOADER_MODIFICATION`, `AUTO_DISABLE_SERVICES`, `AUTO_SECURITY_RELAXATION`, `AUTO_VM_SYSCTL_TUNING`, `AUTO_STORAGE_SCHEDULER_TUNING` e `AUTO_NETWORK_TUNING` permanecem `false` — o comportamento padrão é conservador por desenho.

| Caminho | Conteúdo |
|---|---|
| `/var/lib/lao/changes.tsv` | Journal de intenções (root, `0600`; diretório `0700`) |
| `/var/lib/lao/logs/` | Logs de execuções privilegiadas |
| `/var/lib/lao/security/` | Estado de Ultra Security/firewall/AppArmor (negado ao perfil `lao-admin`) |
| `/var/lib/lao-admin/apparmor/` | Manifesto/backup do instalador da Self-Policy, fora do alcance do confinado |
| `${XDG_STATE_HOME:-$HOME/.local/state}/lao/reports/` | Relatórios `--report` |
| `/etc/sysctl.d/zz-lao-ultra-security.conf` | Só com `--security-persist`; nunca sobrescreve arquivo existente |

Overrides `LAO_*` de ambiente são hooks de teste/administração, **não** fronteira de segurança — e sob root sem `LAO_TEST_MODE=1` o LAO os descarta e fixa um `PATH` de sistema conhecido.

---

<a id="seguranca-rollback"></a>

## 🛡️ Segurança e rollback

Antes de cada escrita runtime suportada:

1. Atributo verificado como arquivo regular, gravável e **não-link**
2. Valor atual lido; segunda leitura detecta alteração concorrente na preparação
3. Intenção anexada ao journal e sincronizada com `sync -f` **antes** da mutação
4. Escrita executada e relida para verificação

O rollback aceita somente módulos/tipos/caminhos previstos, valida formato dos valores e restaura **somente** quando o valor atual ainda coincide com o valor pretendido pelo LAO; é idempotente após restauração. Crash antes da escrita → rollback vê o valor original e não faz nada. Crash depois → o registro prévio permite avaliar a reversão.

Limite documentado: para scheduler de I/O o journal guarda só o nome selecionado (não a lista com colchetes do kernel), então uma alteração externa coincidente com o mesmo valor é indistinguível de autoria própria.

```bash
sudo ./lao --rollback                 # tudo que o LAO registrou
sudo ./lao --rollback-module laptop   # ou cpu, memory, ram, storage, network, security
sudo ./lao --security-rollback
sudo ./lao --apparmor-rollback
```

---

<a id="compatibilidade"></a>

## 🧩 Compatibilidade

Alvo: Linux + Bash 4.4+, conforme as interfaces que o kernel expõe. Detecção de distribuição por `/etc/os-release` (`ID` + tokens `ID_LIKE`) apenas **identifica** um gerenciador já presente (`pacman` / `apt-get` / `dnf5`|`dnf`) — nunca instala pacotes. Família reconhecida não prova repositórios/kernel/boot idênticos em derivadas.

| Família | Sinais | Validação |
|---|---|---|
| Arch (`arch`, `ID_LIKE=arch`; CachyOS, Manjaro, EndeavourOS, BigLinux) | `pacman` se presente | Matriz `os-release` simulada; sem VM Arch |
| Debian/Ubuntu (Debian, Ubuntu, Mint, Pop!_OS, Kali, Zorin, elementary, TUXEDO) | `apt-get` se presente | Execução real em container Debian (x86_64; campanha ARM64 anterior) |
| Fedora/RHEL (Fedora, Nobara, RHEL, CentOS, Rocky, AlmaLinux) | `dnf5`, senão `dnf` | Matriz simulada; sem VM Fedora; SELinux intacto |
| Desconhecida | gerenciador único vira `unverified:`; múltiplos ficam desconhecidos | Simulado |

Arquiteturas (`uname -m` → Kbuild): `x86_64`/`i?86`→`x86` · `aarch64`→`arm64` · `armv*`→`arm` · `ppc64`/`ppc64le`→`powerpc` · `riscv64`→`riscv` · `s390x`→`s390` · outra→valor literal. Mapeamento testado ≠ runtime validado em cada arquitetura — ver [`docs/COMPATIBILITY.md`](docs/COMPATIBILITY.md).

---

<a id="troubleshooting"></a>

## 🔧 Solução de problemas

| Sintoma | Causa provável | Ação |
|---|---|---|
| Governor/EPP “não aplicado” | Valor não consta em `scaling_available_governors` / lista EPP da política, ou há power-manager concorrente | Revise com `--dry-run`, `./lao --module cpu`; pare o conflitante ou use outro perfil — o LAO não força valor não anunciado |
| `--optimize` pede root no meio do plano | Plano contém escrita privilegiada | Reexecute com `sudo` ou use `--dry-run` para só inspecionar |
| `--dry-run` recusado | Combinação sem semântica de simulação (rollback/build/benchmark/watch) | Rode a ação sem `--dry-run` somente após revisar; use diagnose/status para inspecionar |
| Benchmark ignorado/aviso de carga | `sysbench` ausente ou carga de 1 min alta para as threads | Instale `sysbench` por conta própria se quiser medir; repita com máquina ociosa |
| `lao-confined` recusa executar | AppArmor inativo, perfil não carregado ou fora de `enforce`, inventário ilegível — falha fechada por desenho | `./lao --apparmor-self-status` e `./lao --apparmor-audit`; instale a política numa VM com AppArmor ativo antes de concluir qualquer coisa |
| Instalação da Self-Policy recusada | AppArmor inativo/parser/`aa-exec` ausente, destino ocupado, symlink ou dir gravável por grupo/outros | Corrija o pré-requisito; nunca sobrescreva `/etc/apparmor.d/lao` manualmente |
| Rollback “não restaura” | Valor atual diverge do pretendido (edição externa) ou já é o original | Comportamento esperado: o LAO preserva terceiros. Ajuste manualmente se for intencional |
| Laptop não escreve nada | Sem fonte de sistema confiável ou manager bloqueante ativo | `./lao --laptop-status`; bloqueios são explícitos — `--laptop-force` disputa, não resolve conflito com segurança |
| Campo de hardware “não verificado” | Ferramenta opcional ausente, container/VM sem `/sys` completo ou SMBIOS sem permissão | Instale a ferramenta (`dmidecode` etc.) por conta própria ou execute fora do container |
| Erro de ação incompatível | Dois comandos de ação ou modificador sem ação correspondente na mesma execução | Uma ação por execução; confira `./lao --help` |

Lista completa e honesta (inclui AppArmor Manager, RAM simulado, mounts e overrides): [`docs/KNOWN-LIMITATIONS.md`](docs/KNOWN-LIMITATIONS.md)

---

<a id="testes"></a>

## 🧪 Testes

```bash
bash tests/run.sh      # suíte principal (interfaces falsas de sysfs/procfs + stubs de serviços)
bash tests/audit.sh    # 40 probes: matriz distro/arquitetura, fallbacks Laptop, semântica da CLI
bash -n lao lao-confined lib/*.sh tests/*.sh
shellcheck ./lao ./lib/*.sh ./tests/*.sh   # quando disponível
shfmt -d ./lao ./lib/*.sh ./tests/*.sh     # quando disponível
```

**Estado de validação da alpha11 (sem maquiagem):**

| Verificação | Resultado |
|---|---|
| `bash -n` (todos os scripts) | PASS |
| `tests/audit.sh` | 40 probes PASS |
| `tests/run.sh` | 69 PASS / 0 FAIL emitidos — processo excedeu o limite do ambiente na saída/limpeza; encerramento limpo **não confirmado** |
| Parser AppArmor 4.1.0 + `apparmor_parser -N` | PASS — lista exatamente `lao`, `lao-admin` |
| `tests/apparmor-vm-check.sh` | Não testável (status 2): sem LSM AppArmor ativo neste kernel |
| `./lao --version`, `--analyse`, `lao-confined` fail-closed | Executados no container do ambiente de desenvolvimento |

Os testes cobrem, entre outros: normalização de perfis/aliases e matriz `ID`/`ID_LIKE`; pré-avaliação de privilégios; journal prévio e rollback (incl. decimal `08`, preservação externa, symlink/dot-segment); preparação Kbuild simulada; hardening allowlisted; AppArmor Manager com mocks; Laptop AC/bateria e RAM com sysfs/procfs falsos; semântica da CLI. **Não** executados em hardware real/VMs: escritas CPUFreq reais, pressão real de RAM, `mount` real, firewall real, SELinux/AppArmor Enforcing, compilação integral de kernel, suspend/resume. Relatórios históricos em [`docs/TEST-REPORT-1.4.0-alpha9.md`](docs/TEST-REPORT-1.4.0-alpha9.md) e no gauntlet da alpha11 — nenhum ganho de desempenho é reivindicado.

---

<a id="estrutura"></a>

## 🗂️ Estrutura do projeto

```text
linux-adaptive-optimization/
├── lao                              # CLI principal (Bash)
├── lao-confined                     # lançador aa-exec → perfis lao/lao-admin
├── profiles/apparmor/
│   └── lao-self.apparmor.in         # template da política própria
├── lib/
│   ├── common.sh                    # logging, lock, journal, escritas com diário prévio
│   ├── detect.sh                    # OS, CPU, RAM, GPU, virtualização, inventário
│   ├── modules.sh                   # dispatch, CPUFreq/EPP, controles manuais
│   ├── laptop.sh                    # motor AC/bateria (EPP, plataforma, ASPM, SATA, USB)
│   ├── ram.sh                       # RAM Ultra Optimizer (PSI, swap, ZRAM/Zswap, THP, NUMA)
│   ├── state.sh                     # rollback validado, sem sobrescrever conflitos
│   ├── ultra_security.sh            # hardening sysctl + adaptador UFW
│   ├── security_extended.sh         # firewalld/nftables, systemd, SELinux, mounts
│   ├── apparmor.sh                  # AppArmor Manager + instalador da Self-Policy
│   └── kernel_builder.sh            # preparação/compilação local de kernel
├── config/
│   └── default.conf                 # política declarativa (documentação)
├── docs/                            # arquitetura, compatibilidade, auditorias, relatórios
├── tests/
│   ├── run.sh                       # suíte principal
│   ├── audit.sh                     # probes de matriz/CLI
│   └── apparmor-vm-check.sh         # prova DENIED em VM descartável (exige AppArmor ativo)
├── CHANGELOG.md
├── LICENSE
└── README.md
```

---

<a id="desinstalacao"></a>

## 🗑️ Desinstalação

Como não há instalação de sistema, remover é: reverter o que foi aplicado e apagar a pasta extraída.

```bash
sudo ./lao --security-rollback        # sysctl/firewall/serviços/MAC/mounts do LAO, se houver
sudo ./lao --rollback                 # journal geral (preserva edição externa)
sudo ./lao --apparmor-self-rollback   # só se a Self-Policy foi instalada e está inalterada
# depois, apague manualmente o diretório extraído do LAO
```

Observações:

- Controles runtime (governor/EPP, sysctls VM/TCP, scheduler, Laptop/RAM) voltam ao padrão no reboot mesmo sem rollback; rollback apenas antecipa/restaura com segurança
- O drop-in `/etc/sysctl.d/zz-lao-ultra-security.conf` (só existe se você usou `--security-persist`) é removido pelo rollback de segurança **somente** se o hash permanecer o registrado — edição externa é preservada e deve ser removida manualmente
- `--apparmor-self-rollback` recusa remover política editada/fora do manifesto; nesses casos descarregue/remova manualmente como administrador, ciente do que está fazendo
- Logs/estado em `/var/lib/lao/` podem ser removidos manualmente após o rollback, se desejado

---

<a id="documentacao"></a>

## 📚 Documentação adicional

| Documento | Conteúdo |
|---|---|
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Pipeline, interfaces graváveis, formato do journal, modelo de conflito |
| [`docs/COMPATIBILITY.md`](docs/COMPATIBILITY.md) | Matriz distro/arquitetura e classificação real × simulado × não testado |
| [`docs/KNOWN-LIMITATIONS.md`](docs/KNOWN-LIMITATIONS.md) | Limitações conhecidas, sem filtro |
| [`docs/LAPTOP.md`](docs/LAPTOP.md) | Motor AC/bateria: baselines, interfaces, opt-ins/opt-outs |
| [`docs/RAM.md`](docs/RAM.md) · [`docs/RAM-BENCHMARK.md`](docs/RAM-BENCHMARK.md) | RAM Ultra Optimizer e metodologia de benchmark |
| [`docs/APPARMOR-MANAGER.md`](docs/APPARMOR-MANAGER.md) | AppArmor Manager e Self-Policy (instalação, escopo, rollback) |
| [`docs/ULTRA-SECURITY-2.0-ALPHA1.md`](docs/ULTRA-SECURITY-2.0-ALPHA1.md) | Ultra Security 2.0: adaptadores e limites |
| [`docs/RESEARCH.md`](docs/RESEARCH.md) | Referências técnicas (CPUFreq/EPP, VM, scheduler, TCP) |
| [`docs/SECURITY-GAUNTLET-1.4.0-alpha11.md`](docs/SECURITY-GAUNTLET-1.4.0-alpha11.md) | Auditoria adversarial alpha11: achados, correções e o que **não** foi provado |
| [`docs/APPARMOR-POLICY-AUDIT-1.4.0-alpha11.md`](docs/APPARMOR-POLICY-AUDIT-1.4.0-alpha11.md) | Auditoria da política AppArmor por perfil/permissão |
| [`CHANGELOG.md`](CHANGELOG.md) | Histórico por versão (alpha1 → alpha11) |

---

<a id="contribuicao"></a>

## 🤝 Contribuição

Contribuições são bem-vindas — mantendo os invariantes que tornam o LAO confiável:

1. **Sem escrita sem journal**: novo controle gravável precisa de caminho allowlisted revisado, validação do valor anunciado pelo kernel, journal prévio com `sync`, verificação pós-escrita e rollback parser-aware quando aplicável (contrato em [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md))
2. **Nada presumido**: suporte se prova lendo `/sys`/`/proc`/ferramenta presente — nunca pelo nome de CPU, GPU ou distribuição
3. **Testes com interfaces falsas**: cubra entrada inválida, conflito externo e rollback; rode `bash tests/run.sh` e `bash tests/audit.sh`
4. **Honestidade de escopo**: se algo é diagnóstico, simulado ou não testado em hardware real, documente assim — não promova a “implementado”
5. Mudanças de AppArmor/firewall/systemd devem permanecer **opt-in explícito**, sem tocar bootloader, initramfs, `lsm=` ou políticas de terceiros automaticamente

---

<a id="licenca"></a>

## 📄 Licença

MIT — consulte [`LICENSE`](LICENSE). Copyright © 2026 LAO contributors.

> **Estado da versão:** 1.4.0-alpha11 mantém os motores de CPU, Laptop, RAM Ultra Optimizer, Ultra Security 2.0 e AppArmor (Manager + Self-Policy), com correções pós-gauntlet de segurança/compatibilidade. Continua **alpha**: motores Laptop/RAM validados com interfaces simuladas, parser AppArmor validado, mas confinamento AppArmor real, matriz de hardware e VMs por distribuição ainda pendentes de teste em kernel/sistema com AppArmor ativo.

<div align="center">

**Diagnóstico primeiro. Escrita só com evidência. Rollback sempre que possível.** ⚡

</div>
