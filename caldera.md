# CALDERA Deep Analysis: ATT&CK Coverage, Extensibility & Picus BAS Comparison

---

## 1. Introduction to MITRE CALDERA

### What is CALDERA?

**MITRE CALDERA** is a free, open-source cybersecurity platform developed by [MITRE Corporation](https://www.mitre.org/) — the same organization that created the ATT&CK framework. It is designed to **automate adversary emulation, assist manual red teams, and automate incident response**. CALDERA acts as a scalable, automated adversary emulation platform built entirely on the [MITRE ATT&CK framework](https://attack.mitre.org/).

In simple terms: CALDERA lets you **simulate real-world cyberattacks** against your own infrastructure to test how well your defenses hold up — without needing an actual attacker.

### Why Does CALDERA Exist?

Traditional security testing relies heavily on manual penetration testing — expensive, slow, and inconsistent. CALDERA solves this by providing:

- **Automated adversary emulation** — replay known APT attack chains automatically
- **Reproducible testing** — same attack, same way, every time
- **ATT&CK-native operations** — every action maps directly to a real-world technique
- **Purple team enablement** — both red team (attack) and blue team (defense) in one platform

### Core Components

CALDERA consists of two main parts:

```mermaid
graph TB
    subgraph CALDERA ["MITRE CALDERA Platform"]
        direction TB

        subgraph CORE ["Core System (this repository)"]
            C2["C2 Server<br/><i>Async Command & Control</i>"]
            API["REST API<br/><i>Full CRUD for all objects</i>"]
            UI["Web Interface<br/><i>VueJS (Magma) UI</i>"]
            ENGINE["Planning Engine<br/><i>Autonomous decision-making</i>"]
            C2 --- API --- UI --- ENGINE
        end

        subgraph PLUGINS ["Plugin Ecosystem (16 official plugins)"]
            direction LR

            subgraph RED ["Red Team"]
                STOCK["Stockpile<br/><i>Core TTP library</i>"]
                ATOMIC["Atomic<br/><i>Atomic Red Team tests</i>"]
                ACCESS["Access<br/><i>Initial access tools</i>"]
                EMU["Emu<br/><i>CTID emulation plans</i>"]
                MANX["Manx<br/><i>Reverse shells</i>"]
            end

            subgraph BLUE ["Blue Team"]
                RESP["Response<br/><i>Incident response</i>"]
                GAME["GameBoard<br/><i>Red vs Blue viz</i>"]
            end

            subgraph INFRA ["Infrastructure"]
                SAND["Sandcat<br/><i>Default Go agent</i>"]
                BUILD["Builder<br/><i>Payload compiler</i>"]
                SSL_P["SSL<br/><i>HTTPS support</i>"]
                MAGMA["Magma<br/><i>VueJS UI</i>"]
            end

            subgraph INTEL ["Intelligence & Training"]
                COMP["Compass<br/><i>ATT&CK visualizations</i>"]
                DEBR["Debrief<br/><i>Operation insights</i>"]
                TRAIN["Training<br/><i>CTF-style course</i>"]
                FIELD["Fieldmanual<br/><i>Documentation</i>"]
            end
        end
    end

    style CALDERA fill:#0d1117,stroke:#30363d,color:#c9d1d9
    style CORE fill:#161b22,stroke:#e94560,color:#c9d1d9
    style PLUGINS fill:#161b22,stroke:#0f3460,color:#c9d1d9
    style RED fill:#1a1a2e,stroke:#e94560,color:#c9d1d9
    style BLUE fill:#1a1a2e,stroke:#3498db,color:#c9d1d9
    style INFRA fill:#1a1a2e,stroke:#7f8c8d,color:#c9d1d9
    style INTEL fill:#1a1a2e,stroke:#f39c12,color:#c9d1d9
```

### How CALDERA Works — The Big Picture

```mermaid
sequenceDiagram
    participant User as Operator
    participant Server as CALDERA Server
    participant Planner as Planner (AI)
    participant Agent as Agent (on target)
    participant KB as Knowledge Base

    User->>Server: Create Operation<br/>(select Adversary + Agent group)
    Server->>Planner: Start planning loop

    loop Until Objective Complete
        Planner->>KB: Query available facts
        KB-->>Planner: Known facts & relationships
        Planner->>Planner: Score abilities<br/>(reward + look-ahead)
        Planner->>Server: Select best ability → create Link
        Server->>Agent: Send command to execute
        Agent->>Agent: Execute command on target
        Agent-->>Server: Return output
        Server->>KB: Parse output → extract new Facts
    end

    Server-->>User: Operation complete → Report
```

### Key Concepts at a Glance

| Concept | What It Is | Real-World Analogy |
|---|---|---|
| **Ability** | A single ATT&CK technique implementation (YAML) | A specific attack move (e.g., "run mimikatz") |
| **Adversary** | An ordered list of abilities forming an attack plan | An APT playbook (e.g., "APT29 attack chain") |
| **Agent** | Software deployed on a target that executes commands | A remote access tool / implant on a compromised host |
| **Operation** | A running instance of an adversary against agents | A red team engagement |
| **Planner** | AI that decides which ability to run next | The red team lead making tactical decisions |
| **Fact** | A piece of knowledge (e.g., username, IP address) | Intel gathered during reconnaissance |
| **Link** | One executed ability on one agent | A single step in the kill chain |
| **Source** | Pre-seeded facts to start an operation | Initial intel provided before the engagement |
| **Objective** | Goal conditions that end the operation | "Mission complete when Domain Admin achieved" |
| **Parser** | Code that extracts facts from command output | Analyst reading tool output and noting findings |
| **Plugin** | Modular extension adding capabilities | A toolkit bolted onto the platform |

### Supported Platforms & Requirements

| Component | Supported |
|---|---|
| **Server OS** | Linux, macOS |
| **Agent targets** | Windows, Linux, macOS |
| **Python** | 3.10+ |
| **Optional** | GoLang 1.24+ (for compiling agents), NodeJS v16+ (for UI) |
| **Hardware** | 8GB+ RAM, 2+ CPUs recommended |

### Quick Start

```bash
# Clone with all plugins
git clone https://github.com/mitre/caldera.git --recursive
cd caldera

# Set up virtual environment
python3 -m venv .calderavenv && source .calderavenv/bin/activate

# Install and launch
pip3 install -r requirements.txt
python3 server.py --insecure --build

# Open http://localhost:8888  (login: red / admin)
```

### CALDERA in the Security Ecosystem

```mermaid
graph LR
    subgraph OFFENSIVE ["Offensive Security Tools"]
        CALDERA["CALDERA<br/><i>Adversary Emulation</i>"]
        COBALT["Cobalt Strike<br/><i>Commercial C2</i>"]
        METASPLOIT["Metasploit<br/><i>Exploit Framework</i>"]
    end

    subgraph FRAMEWORKS ["Knowledge Bases"]
        ATTACK["MITRE ATT&CK<br/><i>Technique taxonomy</i>"]
        ART["Atomic Red Team<br/><i>Test library</i>"]
    end

    subgraph DEFENSIVE ["Defensive Tools"]
        SIEM["SIEM / SOC<br/><i>Splunk, Elastic</i>"]
        EDR["EDR<br/><i>CrowdStrike, Defender</i>"]
        BAS["BAS Platforms<br/><i>Picus, Cymulate</i>"]
    end

    ATTACK -->|"techniques define"| CALDERA
    ART -->|"integrated as plugin"| CALDERA
    CALDERA -->|"tests effectiveness of"| SIEM
    CALDERA -->|"validates detections in"| EDR
    CALDERA <-->|"complementary to"| BAS
    CALDERA -.->|"open-source alternative to"| COBALT

    style CALDERA fill:#e94560,color:#fff,stroke:#fff
    style ATTACK fill:#f39c12,color:#fff
    style ART fill:#e67e22,color:#fff
    style OFFENSIVE fill:#1a1a2e,stroke:#e94560,color:#c9d1d9
    style FRAMEWORKS fill:#1a1a2e,stroke:#f39c12,color:#c9d1d9
    style DEFENSIVE fill:#1a1a2e,stroke:#3498db,color:#c9d1d9
```

### Who Uses CALDERA?

- **Red Teams** — automate adversary emulation campaigns
- **Blue Teams** — validate detection and response capabilities
- **Purple Teams** — run collaborative attack/defense exercises
- **Security Researchers** — test novel TTPs in controlled environments
- **Educators & Students** — learn ATT&CK techniques hands-on (built-in CTF training)
- **Compliance Teams** — demonstrate security control effectiveness

---

## 2. Architecture & Data Model — How Everything Relates

### ATT&CK Mapping Hierarchy

```mermaid
graph LR
    MATRIX["MITRE ATT&CK<br/>Enterprise Matrix"]
    MATRIX --> T1["Tactic<br/><i>e.g. Execution</i>"]
    MATRIX --> T2["Tactic<br/><i>e.g. Discovery</i>"]
    MATRIX --> T3["Tactic<br/><i>e.g. Exfiltration</i>"]

    T1 --> TECH1["Technique T1059<br/><i>Command Interpreter</i>"]
    T1 --> TECH2["Technique T1047<br/><i>WMI</i>"]

    TECH1 --> SUB1["T1059.001<br/><i>PowerShell</i>"]
    TECH1 --> SUB2["T1059.004<br/><i>Unix Shell</i>"]

    SUB1 --> A1["Ability: Stop PS<br/><i>Get-Process | Stop</i>"]
    SUB1 --> A2["Ability: Impersonate<br/><i>Start-Process -Cred</i>"]
    SUB2 --> A3["Ability: Reverse Shell<br/><i>bash -i >& /dev/tcp</i>"]

    A1 --> E1["Executor: windows/psh"]
    A2 --> E2["Executor: windows/psh"]
    A3 --> E3["Executor: linux/sh"]

    style MATRIX fill:#c0392b,color:#fff
    style T1 fill:#e74c3c,color:#fff
    style T2 fill:#e74c3c,color:#fff
    style T3 fill:#e74c3c,color:#fff
    style TECH1 fill:#e67e22,color:#fff
    style TECH2 fill:#e67e22,color:#fff
    style SUB1 fill:#f39c12,color:#fff
    style SUB2 fill:#f39c12,color:#fff
    style A1 fill:#27ae60,color:#fff
    style A2 fill:#27ae60,color:#fff
    style A3 fill:#27ae60,color:#fff
    style E1 fill:#2980b9,color:#fff
    style E2 fill:#2980b9,color:#fff
    style E3 fill:#2980b9,color:#fff
```

### Key Relationships

| From | To | Relationship |
|---|---|---|
| **Adversary** | **Abilities** | `atomic_ordering` — ordered list of ability UUIDs |
| **Ability** | **ATT&CK Tactic** | `tactic` field (e.g., `discovery`, `execution`) |
| **Ability** | **ATT&CK Technique** | `technique.attack_id` (e.g., `T1059.001`) |
| **Ability** | **Executors** | Multiple per platform (windows/psh, linux/sh, darwin/sh) |
| **Executor** | **Payloads** | Files uploaded to agent before execution |
| **Executor** | **Parsers** | Extract **Facts** from command output |
| **Facts** | **Next Ability** | Variables `#{host.user.name}` filled from extracted facts |
| **Requirements** | **Ability** | Gates execution until prerequisite facts/relationships exist |
| **Operation** | **Links** | Chain of executed ability instances across agents |
| **Objective** | **Goals** | Fact-matching conditions that end the operation |

### The Fact-Chaining Engine (What Makes CALDERA Autonomous)

```mermaid
graph LR
    subgraph STEP1 ["Step 1: Discovery"]
        A1["Ability A<br/><b>whoami</b>"]
        A1 -->|runs| CMD1["sh: whoami"]
        CMD1 -->|output: 'admin'| P1["Parser:<br/>regex extract"]
    end

    subgraph KNOWLEDGE ["Knowledge Graph"]
        F1["Fact:<br/>host.user.name = <b>admin</b>"]
    end

    subgraph STEP2 ["Step 2: Credential Access"]
        A2["Ability B<br/><b>net user #{host.user.name}</b>"]
        A2 -->|resolves to| CMD2["cmd: net user admin"]
    end

    P1 -->|"creates fact"| F1
    F1 -->|"fills #{host.user.name}"| A2

    style STEP1 fill:#1b4332,stroke:#40916c,color:#fff
    style KNOWLEDGE fill:#7b2cbf,stroke:#c77dff,color:#fff
    style STEP2 fill:#003049,stroke:#669bbc,color:#fff
```

The **Planner** uses look-ahead scoring to decide which ability to run next, calculating future reward based on what facts an ability's parsers will produce and which subsequent abilities those facts unlock.

### Complete Execution Flow

```mermaid
flowchart TD
    START(["User Creates Operation"]) --> INIT

    subgraph INIT ["1 - INITIALIZATION"]
        I1["Select Adversary, Planner, Agents"]
        I2["Load Objective & Source facts"]
        I3["Set state = RUNNING"]
        I1 --> I2 --> I3
    end

    INIT --> LOOP

    subgraph LOOP ["2 - EXECUTION LOOP"]
        direction TB

        PLAN["PLANNER DECIDES NEXT ABILITY<br/><i>Score abilities: reward + look-ahead<br/>Match agent platform & privilege</i>"]

        PLAN --> SUBST

        SUBST["FACT SUBSTITUTION<br/><i>Find #{variables} in command<br/>Fill from knowledge graph<br/>Create link per fact combo</i>"]

        SUBST --> GATE

        GATE{"REQUIREMENTS<br/>MET?"}

        GATE -->|No| SKIP["Skip / Discard Link"]
        GATE -->|Yes| EXEC

        EXEC["EXECUTE ON AGENT<br/><i>Agent runs command<br/>Captures output</i>"]

        EXEC --> PARSE

        PARSE["PARSE OUTPUT<br/><i>Extract new Facts<br/>Create Relationships<br/>Update knowledge graph</i>"]

        PARSE --> CHECK

        CHECK{"OBJECTIVE<br/>COMPLETE?"}

        CHECK -->|No| PLAN
        SKIP --> PLAN
    end

    CHECK -->|Yes| DONE

    subgraph DONE ["3 - COMPLETION"]
        D1["Generate Report"]
        D2["Export Facts & Relationships"]
        D3["Set state = FINISHED"]
        D1 --> D2 --> D3
    end

    style START fill:#e94560,color:#fff
    style INIT fill:#1a1a2e,stroke:#e94560,color:#fff
    style LOOP fill:#16213e,stroke:#0f3460,color:#fff
    style DONE fill:#1a1a2e,stroke:#27ae60,color:#fff
    style GATE fill:#e67e22,color:#fff
    style CHECK fill:#27ae60,color:#fff
    style SKIP fill:#7f8c8d,color:#fff
```

---

## 3. Exact ATT&CK Technique Counts (From Actual Files)

### Grand Totals

| Metric | Count |
|---|---|
| **Total Ability YAML files** | **1,986** |
| **Unique Technique+Subtechnique IDs** | **337** |
| **Unique Base Techniques (T1xxx)** | **148** |
| **ATT&CK Tactics covered** | **14 of 14** (all standard tactics) |
| **Additional custom tactics** | 7 (detection, hunt, response, setup, training, verification, multiple) |

### Per-Plugin Breakdown

| Plugin | Ability Files | Unique Techniques | Base Techniques | Tactics |
|---|---|---|---|---|
| **atomic** (Atomic Red Team) | 1,728 | 323 | 141 | 14 |
| **stockpile** (core library) | 209 | 111 | 88 | 11 |
| **response** (blue team) | 37 | 6 | 5 | 5 |
| **training** | 6 | 0 | 0 | 1 |
| **access** | 2 | 2 | 2 | 2 |
| **gameboard** | 2 | 0 | 0 | 1 |
| **manx** | 1 | 1 | 1 | 1 |
| **sandcat** | 1 | 1 | 1 | 1 |

### Tactic Distribution (Stockpile — Core Native Abilities)

| Tactic | Abilities | Example Techniques |
|---|---|---|
| **Discovery** | 67 | T1082, T1083, T1018, T1057, T1518 |
| **Collection** | 16 | T1005, T1113, T1115, T1119 |
| **Defense Evasion** | 15 | T1070.001/003/004, T1055, T1562.001 |
| **Exfiltration** | 13 | T1041, T1048.003, T1537, T1567 |
| **Lateral Movement** | 10 | T1021.002/004/006, T1570 |
| **Credential Access** | 10 | T1003, T1003.001, T1040, T1552 |
| **Execution** | 9 | T1059.001/002/004, T1047 |
| **Privilege Escalation** | 8 | T1548.001/002, T1055, T1543.003 |
| **Impact** | 8 | T1489, T1491, T1496, T1499 |
| **Persistence** | 3 | T1543.003, T1574.010 |
| **Command & Control** | 3 | T1071, T1071.001, T1105 |

### Coverage vs Full ATT&CK Matrix

MITRE ATT&CK Enterprise v18 has **203 base techniques** and **453 subtechniques** (~656 total). CALDERA covers:

- **148 / 203 base techniques = ~73%**
- **337 / 656 total technique+subtechniques = ~51%**
- **14 / 14 tactics = 100%**

---

## 4. Difficulty of Creating New Components

### Ability Creation — 3 Methods

**Method A: YAML File (Easiest)**

A minimal ability is just a YAML file dropped into `plugins/stockpile/data/abilities/{tactic}/`:

```yaml
- id: my-uuid-here
  name: List running processes
  description: Get all running processes
  tactic: discovery
  technique:
    attack_id: T1057
    name: Process Discovery
  platforms:
    linux:
      sh:
        command: ps aux
    windows:
      psh:
        command: Get-Process
```

**Method B: REST API** — `POST /api/v2/abilities` with JSON body

**Method C: Web UI** — Click "+ Create an Ability" in the abilities page, fill form

### Complex Ability Example (with parser, payload, cleanup)

```yaml
- id: 315cedf1-4a3a-4015-b63f-149d64bacbbc
  name: Emulate Administrator Tasks
  description: Emulate administrator tasks on a system in a separate process
  tactic: execution
  technique:
    attack_id: T1059.001
    name: "Command and Scripting Interpreter: PowerShell"
  platforms:
    windows:
      psh,pwsh:
        command: |
          start powershell.exe -ArgumentList "-NoP","-StA","-ExecutionPolicy","bypass",".\Emulate-Administrator-Tasks.ps1"
        cleanup: |
          Remove-Item -Force -Path ".\Emulate-Administrator-Tasks.ps1"
        payloads:
        - Emulate-Administrator-Tasks.ps1
```

### Adversary Creation

An adversary is just an ordered list of ability UUIDs:

```yaml
id: 01c96671-afd3-47d4-8d31-8c116cc0221a
name: Advanced Thief via DropBox
description: Find, stage, and exfiltrate sensitive files over DropBox
atomic_ordering:
  - 10fad81e-3f68-47be-83b6-fbee7711c6a9  # Advanced File Search and Stager
  - 30a8cf10-73dc-497c-8261-a64cc9e91505  # Package Staged Files
  - 3ce95a28-25fc-4a7e-a0cd-0fdb190e2081  # Exfil to DropBox
```

### Difficulty Ratings Summary

| Component | Difficulty | Time | What's Needed |
|---|---|---|---|
| **Simple Ability** (1 command, no parser) | **Very Easy** | 5-10 min | Just a YAML file |
| **Multi-platform Ability** (Win+Lin+Mac) | **Easy** | 15-30 min | Multiple executor blocks |
| **Ability with Parser** (extracts facts) | **Medium** | 30-120 min | YAML + understand fact model |
| **Ability with Custom Parser** | **Medium-Hard** | 1-2 hours | Python class + regex |
| **Ability with Requirements** | **Medium-Hard** | 1-2 hours | Understand relationship gating |
| **Ability with Payload** (static script) | **Easy** | 10-15 min | Drop file + register in payloads.yml |
| **Ability with Compiled Payload** (Go) | **Hard** | 2-4 hours | Go programming + cross-compile |
| **Adversary Profile** | **Very Easy** | 5-10 min | Just list ability UUIDs in order |
| **New Plugin** (data only) | **Easy** | 1-2 hours | hook.py + data directory |
| **New Plugin** (with service) | **Medium** | 4-8 hours | Python async service + routes |
| **New Agent/Implant** | **Hard** | 1-2 weeks | Full C2 protocol implementation |

### End-to-End: Creating a Complete Attack Scenario

```
Step 1: Write 3-5 ability YAMLs                     → 30 min (Easy)
Step 2: Add parsers so facts chain between them      → 1 hour (Medium)
Step 3: Register any custom payloads                 → 10 min (Easy)
Step 4: Create adversary YAML linking abilities      → 5 min (Very Easy)
Step 5: Test in operation                            → 30 min
─────────────────────────────────────────────────────────────
Total: ~2-3 hours for a custom multi-step scenario
```

### Verifying Abilities Work

| Check | How |
|---|---|
| **YAML syntax valid** | CALDERA auto-loads on startup; errors appear in server logs |
| **Ability appears in UI** | Navigate to `/abilities`, filter by tactic |
| **Command executes** | Run manual operation with single ability against test agent |
| **Parser extracts facts** | Check operation results → "Facts learned" in debrief plugin |
| **Full chain works** | Run adversary operation, verify links in chain view |
| **REST API test** | `GET /api/v2/abilities/{id}` to verify loaded correctly |

---

## 5. CALDERA vs Picus BAS — Comprehensive Comparison

### Scale & Coverage

> **Note on counting methodology:** A CALDERA "ability" is **not** equivalent to a Picus "attack action."
> One CALDERA ability can contain multiple executors (e.g., Windows/psh + Linux/sh + macOS/sh),
> each with its own command, cleanup, and variations. A fairer apple-to-apple comparison uses
> **executable commands** — the actual runnable attack steps across all platforms.

| Dimension | **CALDERA** | **Picus Security** |
|---|---|---|
| **Type** | Open-source adversary emulation | Commercial BAS platform |
| **Cost** | Free (Apache 2.0) | Enterprise licensing ($$$$) |
| **Abilities (multi-platform units)** | **1,986** | N/A (not structured this way) |
| **Executable commands (attack actions)** | **2,312** (+ 1,993 cleanup actions) | **27,000+** attack actions |
| **Threat samples** | ~2,312 (commands are the threats) | **30,000+** (malware, exploits, web attacks) |
| **ATT&CK techniques (with sub)** | **337** | Claims **all post-compromise** + pre-compromise |
| **ATT&CK base techniques** | **148 / 203** (~73%) | Not publicly disclosed, claimed near-complete |
| **ATT&CK tactics** | 14/14 (100%) | 14/14 (100%) |
| **Update frequency** | Community-driven, periodic | **Within 24 hours** of emerging threats |
| **APT scenarios** | ~18 adversary profiles | **Hundreds** of APT-driven scenarios |
| **Runtime expansion** | Abilities multiply at runtime via fact substitution (1 ability × N discovered hosts = N links) | Static — each action runs as-is |

#### Why the Raw Numbers Still Differ (~10x Gap)

| Factor | Explanation |
|---|---|
| **Scope** | Picus includes email, web app, network infiltration, and malware sample replay — CALDERA focuses on endpoint post-compromise |
| **Malware samples** | Picus replays 30,000+ real malware binaries; CALDERA uses live commands, not sample replay |
| **Parameterization** | Picus pre-generates variants (same technique, different parameters); CALDERA generates variants dynamically at runtime from discovered facts |
| **Commercial incentive** | Higher numbers sell better — Picus counts every variant/parameter combo; CALDERA groups them logically |

### Functional Comparison

| Capability | **CALDERA** | **Picus** |
|---|---|---|
| **Pre-compromise** (Recon, Initial Access) | Weak (3-5 techniques) | **Strong** (phishing, exploit, web app) |
| **Post-compromise** (Exec → Impact) | **Strong** (bulk of coverage) | **Strong** (full kill chain) |
| **Endpoint attacks** | **Strong** (Win/Lin/Mac real commands) | **Strong** (multi-vendor) |
| **Network infiltration** | Limited | **Dedicated module** |
| **Web application attacks** | None | **Dedicated module** |
| **Email/phishing attacks** | None | **Dedicated module** |
| **Cloud/Container** | Some (via Atomic plugin) | Supported |
| **Autonomous chaining** | **Yes** — fact-driven planner AI | No — predefined scenarios |
| **Custom technique creation** | **Yes** — YAML/API/UI (minutes) | Limited — vendor-managed library |
| **Open source / auditable** | **Yes** — full source code | No — proprietary |

### Operational Differences

| Aspect | **CALDERA** | **Picus** |
|---|---|---|
| **Execution model** | Real commands on real agents | Safe simulation with controlled payloads |
| **Production safety** | **Lab/controlled only** — runs real attacks | **Production-safe** — designed for live environments |
| **Remediation guidance** | None | **Vendor-specific** (Palo Alto, CrowdStrike, Splunk rules) |
| **Detection validation** | Manual (check your SIEM) | **Automated** — measures prevention & detection % |
| **Reporting** | Basic operation reports | Executive dashboards, compliance reports |
| **Vendor integrations** | Plugin-based | **30+ integrations** (SIEM, EDR, firewall) |
| **ATT&CK heatmap** | Via Navigator plugin | Interactive with prevention/detection scoring |

### Extensibility Comparison

| Aspect | **CALDERA** | **Picus** |
|---|---|---|
| **Add new technique** | **5-10 min** (YAML file) | Not user-extensible (vendor-managed) |
| **Add new scenario** | **5 min** (adversary YAML) | Request from vendor or use predefined |
| **Add new payload** | **10-15 min** (file + config) | Not user-extensible |
| **Custom parsers/logic** | **1-2 hours** (Python) | Not available |
| **Plugin ecosystem** | **Open** — anyone can build | Closed ecosystem |
| **API access** | **Full REST API** (CRUD everything) | API available but library is managed |

### When to Use Which

| Scenario | Recommendation |
|---|---|
| Security research / academic / CTF | **CALDERA** |
| Budget-constrained team | **CALDERA** |
| Custom adversary emulation with novel TTPs | **CALDERA** |
| Purple team exercises needing full control | **CALDERA** |
| Continuous automated validation in production | **Picus** |
| Executive reporting & compliance (PCI, HIPAA, NIST) | **Picus** |
| "How well does my CrowdStrike/Splunk detect X?" | **Picus** |
| Vendor-specific remediation ("add this Snort rule") | **Picus** |
| Large enterprise with 30+ security tools | **Picus** |
| Both custom research + continuous validation | **Both together** |

---

## 6. Summary

**CALDERA** is a **research-grade, infinitely extensible emulation engine** — you can add a new ATT&CK technique in 5 minutes with a YAML file, build autonomous multi-step attack chains with fact-driven planners, and customize everything. It covers **337 technique/subtechniques (148 base, ~73% of ATT&CK)** across **1,986 abilities**. The tradeoff: it runs real attacks (lab only), has no vendor-specific remediation, and requires manual detection validation.

**Picus** is an **enterprise-grade, production-safe validation platform** with **30,000+ threat samples and 27,000+ attack actions**, covering the full kill chain including email, web, and network attacks. It automatically measures your prevention/detection rates and tells you exactly which vendor rules to add. The tradeoff: it's expensive, closed-source, and you can't add your own custom techniques.

Many mature security teams use **both**: CALDERA for custom red team research and novel TTP development, Picus for continuous automated posture validation against their deployed security controls.

---

## Sources

- [Picus BAS Platform](https://www.picussecurity.com/breach-and-attack-simulation)
- [Picus Threat Library](https://www.picussecurity.com/product/picus-threat-library)
- [Picus MITRE ATT&CK Framework](https://www.picussecurity.com/mitre-attack-framework)
- [Picus Red Report 2026](https://www.picussecurity.com/red-report)
- [Picus Mitigation Library](https://www.picussecurity.com/product/mitigation-library)
- [Picus: Data-Driven Comparison of Open Source Adversary Emulation Tools](https://www.picussecurity.com/resource/blog/data-driven-comparison-between-open-source-adversary-emulation-tools)
