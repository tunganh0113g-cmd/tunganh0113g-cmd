<a href="https://chauw9.asia">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img alt="chauw9 — Đặng Châu · Java Systems, Minecraft Fabric &amp; Paper/Folia, Reverse Engineering" src="./assets/banner-light.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://chauw9.asia"><strong>chauw9.asia</strong></a> &nbsp;&middot;&nbsp;
  <a href="mailto:tunganh0113g@gmail.com">tunganh0113g@gmail.com</a> &nbsp;&middot;&nbsp;
  <a href="https://github.com/tunganh0113g-cmd?tab=repositories">Repositories</a>
</p>

I build **Java systems**, **Minecraft Fabric clients &amp; Paper/Folia plugins**, and **bytecode analysis tooling** — focusing on packet-level client verification, Mixin architecture, autonomous pathfinding, and clean JVM deobfuscation.

### Selected Work

| Project | Stack | Summary |
| :--- | :--- | :--- |
| **[LuminolSpoof](https://github.com/tunganh0113g-cmd/LuminolSpoof)** | `Java` `Paper/Folia` `PacketEvents` | Anti-spoof and client-verification plugin with brand/channel/vhost checks, Sign &amp; Anvil translation/keybind probing (128 mod signatures), optional limbo hold, surge guard, client API hooks, Discord alerts, staff GUI, PlaceholderAPI, and a public Java API. |
| **[king-addon](https://github.com/tunganh0113g-cmd/king-addon)** | `Java` `Fabric 1.21.11` `Meteor` | SMP automation addon (16 modules) built on `SmartPathfinder` — a GrimAC-aware 3D A\* navigation engine with persistent session storage and Windows System Tray background mode. |
| **[chauw9.asia](https://chauw9.asia)** | `HTML` `CSS` `JavaScript` | Personal developer site and profile portal. |
| **King Client** *(Private)* | `Java` `Fabric 1.21.x` `Mixins` | Custom modular Minecraft Fabric client with specialized event handling and rendering pipelines. |

### Source Recovery Archive

Clean deobfuscation, Yarn 1.21.11 remapping, and structural recovery studies for Minecraft Fabric clients and addons:

| Repository | Notes |
| :--- | :--- |
| **[Student-Addon-SRC](https://github.com/tunganh0113g-cmd/Student-Addon-SRC)** | 76,538 encrypted constants resolved, 20,848 `invokedynamic` calls stripped, rebuilt for Fabric 1.21.11 with Yarn mappings (81 modules, 26 mixins). |
| **[Alice-Addon-SRC](https://github.com/tunganh0113g-cmd/Alice-Addon-SRC)** | Deobfuscated `1.21.11-alice.12` addon source; stealer payloads removed, `ConstantDynamic` / `InvokeDynamic` resolved, Yarn mapped. |
| **[HiewClient-Src](https://github.com/tunganh0113g-cmd/HiewClient-Src)** | Recovered `hiew` v1.0.3 (704 top-level classes via Vineflower 1.11.1), mapped to Yarn 1.21.11 with recovery notes. |
| **[Alice-Client-Src](https://github.com/tunganh0113g-cmd/Alice-Client-Src)** | Standalone ALICE Client `0.1.0-dev` source archive targeting Minecraft 1.21.11. |
| **[seatech-addon-src](https://github.com/tunganh0113g-cmd/seatech-addon-src)** | Decompiled and rebuilt SeaTech Easyplace `1.0.3` addon source mapped to Yarn 1.21.11. |

### Stack

| Area | Tools |
| :--- | :--- |
| **Languages** | `Java (17 / 21 / 25)` `JVM Bytecode` `Python` `SQL` `JavaScript` `HTML / CSS` |
| **Minecraft &amp; Runtime** | `Fabric Loader` `Fabric Loom` `Sponge Mixin` `Meteor Client` `Paper / Folia` `PacketEvents` `ASM` |
| **Reverse Engineering** | `Vineflower` `JADX` `Bytecode Viewer` `ProGuard` `Yarn Mappings` |
| **Build &amp; Tooling** | `Gradle (Groovy / KTS)` `Apache Maven` `Git` `GitHub Actions` `IntelliJ IDEA` `VS Code` |

---

<sub>Open to Java systems, Minecraft client/plugin engineering, and bytecode tooling collaborations.</sub>
