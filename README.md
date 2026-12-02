<div align="center">

```text
+------------------------------------------------------------------------------+
|  SXFIYAN // SYSTEMS SECURITY · OPEN-SOURCE INFRASTRUCTURE · P2P CRYPTO       |
+------------------------------------------------------------------------------+
```

> *"culture shouldn't exist only for those who can afford it."*

</div>

---

## `0x00` // MANIFESTO

I build **free, open-source, local-first alternatives** to closed-source software.

Proprietary tools hide how they work, lock your data behind paywalls, and force cloud dependencies where none are needed. Software should be inspectable, self-hostable, and owned by the person running it.

- **Principle 1:** No unnecessary cloud relays, accounts, or telemetry.
- **Principle 2:** Security through verifiable cryptography and open source code, never obscurity.
- **Principle 3:** Minimal resource usage. Native binaries over bloated runtimes.

---

## `0x01` // SPECIFICATION

```ini
[operator]
handle        = sxfiyan
domain        = systems_security, p2p_networking, digital_forensics, osint
languages     = Rust, Python, C, Shell
targets       = macOS (AppKit / launchd), Linux (systemd)
stance        = open-source alternative advocate

[design_rules]
architecture  = peer-to-peer, local-first, zero-trust
verification  = mutual TLS (rustls), X.509 cert pinning, BLAKE3
interface     = deterministic CLI + low-noise native UI
```

---

## `0x02` // PUBLIC_REPOSITORIES

Every repository below is public and inspectable.

| ID | Repository | Language | Purpose & Technical Notes |
| :--- | :--- | :--- | :--- |
| `01` | **[`personal-mesh`](https://github.com/sxfiyan/personal-mesh)** | `Rust` · `Obj-C` | End-to-end encrypted personal device mesh for macOS & Linux. Zero cloud dependencies, `~12 MB` RSS, TCP `53717`, `rustls` mTLS, 6-digit BLAKE3 SAS pairing, 64 KB resumable chunked transfers, `~/Mesh` sync, and a native AppKit Dynamic Island HUD. |
| `02` | **[`connect`](https://github.com/sxfiyan/connect)** | `Rust` · `AppKit` | Companion/evolution of the Personal Mesh control surface and daemon workspace. |
| `03` | **[`investigator-dashboard`](https://github.com/sxfiyan/investigator-dashboard)** | `Security` | Structured dashboard for triaging investigative artifacts and forensic telemetry. |
| `04` | **[`terminal`](https://github.com/sxfiyan/terminal)** | `CLI` | Minimal terminal tooling and command-line workflow utilities. |
| `05` | **[`n8n-workflows`](https://github.com/sxfiyan/n8n-workflows)** | `JSON` | Open collection of self-hostable automation workflows. |

---

## `0x03` // TECHNICAL_DOMAINS

```text
01. CRYPTOGRAPHY & P2P TRANSPORT
    ├── Mutual TLS (rustls) with pinned peer certificates
    ├── BLAKE3 Short Authentication Strings (6-digit MitM verification)
    ├── Auto-routing: local LAN (mDNS) -> Tailscale overlay (100.x.y.z)
    └── Path traversal & frame-size hardening (MAX_FRAME_SIZE = 16 MiB)

02. SECURITY, FORENSICS & OSINT
    ├── Host artifact parsing & deterministic timeline reconstruction
    ├── Network auditing, enumeration & vulnerability verification
    └── Open-source replacements for proprietary security tooling

03. SYSTEMS ENGINEERING
    ├── Multi-crate Rust workspaces & low-level C utilities
    ├── Native OS daemon integration (launchd / systemd)
    └── Python automation & security scripting
```

---

## `0x04` // TELEMETRY

<div align="center">

<img height="170em" src="https://github-readme-stats.vercel.app/api?username=sxfiyan&show_icons=true&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=3fb950&text_color=c9d1d9" alt="GitHub Stats" />
<img height="170em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=sxfiyan&layout=compact&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9" alt="Top Languages" />

</div>

---

```text
[EOF] // source is open. inspect everything.
```
