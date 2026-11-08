# Weblab help

[Help index](https://github.com/weblab-network/weblab/wiki/Home) · [Project overview](https://github.com/weblab-network/weblab/blob/main/README.md)

Start with [installation](https://github.com/weblab-network/weblab/wiki/Installation), then build a small lab using the
[starter exercise](https://github.com/weblab-network/weblab/blob/main/examples/starter.md). These pages describe the current
workspace and its supported profiles.

Release notes: [v0.13.0](https://github.com/weblab-network/weblab/blob/main/docs/releases/v0.13.0.md), [v0.12.0](https://github.com/weblab-network/weblab/blob/main/docs/releases/v0.12.0.md), [v0.11.1](https://github.com/weblab-network/weblab/blob/main/docs/releases/v0.11.1.md), [v0.11.0](https://github.com/weblab-network/weblab/blob/main/docs/releases/v0.11.0.md), [v0.10.2](https://github.com/weblab-network/weblab/blob/main/docs/releases/v0.10.2.md), [v0.10.1](https://github.com/weblab-network/weblab/blob/main/docs/releases/v0.10.1.md), [v0.10.0](https://github.com/weblab-network/weblab/blob/main/docs/releases/v0.10.0.md), [v0.9.1](https://github.com/weblab-network/weblab/blob/main/docs/releases/v0.9.1.md), [v0.9.0](https://github.com/weblab-network/weblab/blob/main/docs/releases/v0.9.0.md), [v0.8.3](https://github.com/weblab-network/weblab/blob/main/docs/releases/v0.8.3.md), [v0.8.2](https://github.com/weblab-network/weblab/blob/main/docs/releases/v0.8.2.md), [v0.8.1](https://github.com/weblab-network/weblab/blob/main/docs/releases/v0.8.1.md), [v0.8.0](https://github.com/weblab-network/weblab/blob/main/docs/releases/v0.8.0.md), [v0.7.0](https://github.com/weblab-network/weblab/blob/main/docs/releases/v0.7.0.md), [v0.6.0](https://github.com/weblab-network/weblab/blob/main/docs/releases/v0.6.0.md),
[v0.5.1](https://github.com/weblab-network/weblab/blob/main/docs/releases/v0.5.1.md). Authentication and shared instructions are available starting with v0.7.0.

## User guide

[External SSH access](https://github.com/weblab-network/weblab/wiki/External-SSH-access) — shared device consoles and optional Internet-node jumpbox.

[Optional authentication and roles](https://github.com/weblab-network/weblab/wiki/Authentication-and-roles) — fixed accounts, login,
writer/reader permissions, admin activity records and current integration limits.

1. [Installation and upgrades](https://github.com/weblab-network/weblab/wiki/Installation) — Docker, native Linux, KVM and remote access.
2. [Images and device profiles](https://github.com/weblab-network/weblab/wiki/Device-profiles) — supported releases, ports, boot and saving.
3. [Topology and window arrangement](https://github.com/weblab-network/weblab/wiki/Topology) — themes, cabling, panels, zoom, fullscreen and tiling.
4. [Consoles](https://github.com/weblab-network/weblab/wiki/Consoles) — tabs, floating windows, mobile keys, clipboard and shared input locks.
5. [Instructions viewer](https://github.com/weblab-network/weblab/wiki/Instructions) — preview Markdown/text exercises and publish them to all stations.
6. [Link failures and traffic monitoring](https://github.com/weblab-network/weblab/wiki/Link-failures) — directional frame loss, carrier controls and packet capture.
7. [Saving and restoring labs](https://github.com/weblab-network/weblab/wiki/Saving-and-restoring-labs) — JSON, configuration snippets, ZIP, logs, workspace reset and state precedence.
8. [Creating practice labs](https://github.com/weblab-network/weblab/wiki/Creating-practice-labs) — topology JSON contract and authoring guidance.
9. [Storage monitoring](https://github.com/weblab-network/weblab/wiki/Storage) — filesystem warnings, per-node usage and growth measurements.
10. [AI assistants and MCP](https://github.com/weblab-network/weblab/wiki/AI-assistants-and-MCP) — optional agent discovery, topology previews and approved starts.
11. [Agent window](https://github.com/weblab-network/weblab/wiki/Agent-window) — optional Ollama/OpenAI conversations, previews and approved lab/console actions.
12. [Troubleshooting](https://github.com/weblab-network/weblab/wiki/Troubleshooting) — common setup, console, storage and networking issues.
13. [Supported scope and limitations](https://github.com/weblab-network/weblab/wiki/Supported-scope) — deployment boundaries and known gaps.

[Prebuilt container images and EXOS demo](https://github.com/weblab-network/weblab/wiki/Container-images-and-EXOS-demo) provide an alternative
to building locally, including a wired introductory topology and bundled EXOS image.

[Native ARM64 source build](https://github.com/weblab-network/weblab/wiki/ARM64-container-labs) — FRR, LL2S and Alpine labs on Linux ARM64,
without KVM or x86 emulation.

[Internet cloud](https://github.com/weblab-network/weblab/wiki/Internet-cloud) — optional IPv4 NAT gateway, live outbound firewall, inbound port forwarding, DNS and return routes
for Internet access from lab PCs and routers (separate prebuilt or locally built helper).

## Examples and contributors

- [Starter lab](https://github.com/weblab-network/weblab/blob/main/examples/starter.md) and [JSON](https://github.com/weblab-network/weblab/blob/main/examples/starter.json).
- [LL2S RSTP/VLAN practice](https://github.com/weblab-network/weblab/blob/main/examples/ll2s-rstp.md) and [JSON](https://github.com/weblab-network/weblab/blob/main/examples/ll2s-rstp.json).
- [FRR OSPF practice](https://github.com/weblab-network/weblab/blob/main/examples/frr-ospf.md) and [JSON](https://github.com/weblab-network/weblab/blob/main/examples/frr-ospf.json), without KVM/vendor images.
- [OSPF practice](https://github.com/weblab-network/weblab/blob/main/examples/ospf-practice.md) and [JSON](https://github.com/weblab-network/weblab/blob/main/examples/ospf-practice.json).
- [Development and testing](https://github.com/weblab-network/weblab/wiki/Development).
- [Agent instructions](https://github.com/weblab-network/weblab/blob/main/AGENTS.md).
- [Third-party notices](https://github.com/weblab-network/weblab/blob/main/THIRD_PARTY.md).

An offline copy of this help is included in the source repository under `docs/`.
The built-in Instructions viewer opens one file at a time; use **Open file**
for another chapter.
