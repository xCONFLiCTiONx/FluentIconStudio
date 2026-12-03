# FluentIconStudio

**FluentIconStudio is a fast Windows desktop studio for browsing, editing, and exporting 10,000+ Microsoft Fluent System Icons and local SVG libraries into Windows ICO, Android, Chrome/PWA, and raster asset packs.**

Instead of hunting through GitHub folders, manually editing SVG attributes in a text editor, and running separate scripts to generate every platform icon size, FluentIconStudio indexes tens of thousands of SVGs in memory, previews them on live contrast canvases, lets you edit XML attributes inline, and exports ready-to-ship packs in one click.

---

## Why FluentIconStudio?

- **Browsing 10,000+ SVGs in File Explorer is slow and blind** — finding the right icon across Regular, Filled, Color, and Light variants takes minutes without instant indexed search.
- **Preparing multi-platform icons is repetitive** — Windows `.ico` files need 7 embedded resolutions, Android requires `mipmap-mdpi` through `xxxhdpi` plus adaptive XML, and Chrome extensions need a Manifest V3 icon set.
- **Quick SVG tweaks shouldn't require a full vector suite** — changing `fill`, `stroke`, `viewBox`, or light/dark colors is tedious in external tools.
- **FluentIconStudio unifies discovery, editing, and export** — combining an in-app official Fluent pack downloader, sub-millisecond search, inline SVG editor, and one-click multi-platform exporters.

---

## Key Features

- **In-App Official Fluent Pack Downloader** — Download and extract the complete official [microsoft/fluentui-system-icons](https://github.com/microsoft/fluentui-system-icons) collection (~10,000+ SVG icons) directly into local AppData with live progress tracking, or open any custom local SVG folder.
- **Sub-Millisecond Search & Style Filtering** — Filter tens of thousands of icons instantly with an in-memory catalog index, debounced search, style filters (`Regular`, `Filled`, `Color`, `Light`), and paginated browsing.
- **Interactive Preview & Inline SVG Source Editor** — Zoom up to 400%, toggle Grid/Light/Dark canvases and Light/Dark icon modes, edit `width`, `height`, `viewBox`, `fill`, `stroke`, or raw XML with auto 512×512 scaling and live Apply & Preview.
- **Multi-Size Windows ICO & Raster Export** — Export multi-image `.ico` files (16, 24, 32, 48, 64, 128, and 256 px) plus a 512×512 master PNG, or save custom-sized PNG, WebP, and JPEG images with saved export presets and transparency control.
- **Android & Chrome/PWA Asset Pack ZIPs** — Generate complete Android `res/mipmap-*` packs (with `ic_launcher_round.png`, `ic_launcher_foreground.png`, v26+ adaptive icon XMLs, and 512px Play Store master) or Chrome Extension/PWA packs (16, 32, 48, 128, 512 px PNGs + Manifest V3 `manifest.json`).
- **Non-Intrusive Desktop Workflow** — Reports progress cleanly in the status bar without disruptive modal popups and automatically restores window bounds across sessions.

---

## How It Works

1. **Load Your Library** — Click **Update Icon Library** to fetch the official Microsoft Fluent System Icons pack into local AppData, or click **Open icon folder…** to browse any local SVG directory.
2. **Search & Filter** — Type keywords to filter instantaneously across thousands of icons and narrow by Regular, Filled, Color, or Light style.
3. **Preview & Customize SVG** — Switch Light/Dark icon modes, inspect transparency on the checker grid, or open the **SVG Source** tab to adjust `fill`, `stroke`, `viewBox`, and formatted XML.
4. **Export Ready-to-Ship Assets** — Export a single PNG/WebP/JPEG, a multi-resolution Windows `.ico` + 512px master PNG, an Android `res/` ZIP pack, or a Chrome/PWA icon pack.

---

## Privacy & Security

- **Local-First Processing** — All SVG indexing, Skia rendering, XML editing, and ZIP/ICO generation run 100% locally on your Windows machine.
- **Explicit Network Use Only** — Internet access is only used when you click **Update Icon Library** to download the public `microsoft/fluentui-system-icons` archive from GitHub.
- **Zero Telemetry or Accounts** — No analytics, no sign-in requirements, and no external cloud conversion servers.
- **Open & Transparent** — Licensed under GPL-3.0 with full third-party attribution in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

## How It Compares

| Capability | Online Icon Converters / Manual Tools | FluentIconStudio |
|---|---|---|
| **Icon Discovery** | Slow web pagination or raw GitHub folders | Sub-millisecond local in-memory search across 10,000+ SVGs |
| **SVG Editing** | External editor required before conversion | Built-in Light/Dark recoloring + root attribute & XML editor |
| **Platform Packaging** | Separate tools for ICO, Android, and Chrome | One-click Windows ICO, Android adaptive ZIP, Chrome/PWA ZIP & raster presets |
| **Privacy & Speed** | Uploads assets to web servers with rate limits | 100% offline Skia rendering and instant local exports |

---

## Credits & Acknowledgments

Special thanks and shout-out to **Microsoft Design** and the creators & contributors of [microsoft/fluentui-system-icons](https://github.com/microsoft/fluentui-system-icons)!

- **Official Repository**: [microsoft/fluentui-system-icons on GitHub](https://github.com/microsoft/fluentui-system-icons)
- **License**: Licensed under the [MIT License](https://github.com/microsoft/fluentui-system-icons/blob/main/LICENSE) by Microsoft Corporation.

## Requirements

- Windows 10 / 11
- .NET 10 SDK
- Internet access on first build to restore NuGet dependencies

## Build and Run

Open `FluentIconStudio.sln` in Visual Studio with a current .NET 10 SDK, or run:

```powershell
dotnet restore .\FluentIconStudio.sln
dotnet build .\FluentIconStudio.sln -c Release
dotnet run --project .\src\FluentIconStudio.csproj
```

Or use the included PowerShell scripts:

```powershell
.\.build.ps1
.\.build-Installer.ps1
```

## Adding Icon Assets

- **Update Icon Library**: Use the built-in **Update Icon Library** button to download and extract the complete official [microsoft/fluentui-system-icons](https://github.com/microsoft/fluentui-system-icons) repository (~10,000+ SVG icons) directly into local AppData.
- **Open icon folder…**: Choose any custom local folder containing SVGs to browse local icon sets. Keep the upstream license and copyright notices alongside any icon assets you redistribute.

## License

Licensed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for details.
