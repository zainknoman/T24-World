<div align="center">

# 🌍 The World of Transact

**Temenos Transact (T24), drawn as a planet you can explore.**<br>
Modules are countries, sub-modules are regions, applications are points on the map,<br>
and every application shows where it belongs and how big it is.

<br>

[![Open the globe](https://img.shields.io/badge/🌍_Open_the_globe-0B1530?style=for-the-badge&logoColor=white)](https://zainknoman.github.io/T24-World/)

![Modules](https://img.shields.io/badge/modules-26-7C8DB5?style=flat-square)
![Sub-modules](https://img.shields.io/badge/sub--modules-327-6FAF9A?style=flat-square)
![Applications](https://img.shields.io/badge/applications-1%2C505-D3A35F?style=flat-square)
![Fields](https://img.shields.io/badge/fields-61%2C224-BE7F72?style=flat-square)
![Releases](https://img.shields.io/badge/releases-R23_%7C_R25-5FA6C0?style=flat-square)
![Install](https://img.shields.io/badge/install-nothing-AE8CC4?style=flat-square)
![Files](https://img.shields.io/badge/single_file-HTML-CF8FA4?style=flat-square)

<br>

<img src="screenshots/globeOverview.png" alt="The World of Transact: the globe overview" width="100%">

</div>

<br>

## 🧭 Contents

| | | |
|---|---|---|
| 🚀 [Quick start](#-quick-start) | 🗺️ [Take the tour](#%EF%B8%8F-take-the-tour) | 🎨 [The regions](#-the-regions) |
| 🧩 [How it fits together](#-how-it-fits-together) | 🔄 [Refreshing the data](#-refreshing-the-data) | ⌨️ [Controls](#%EF%B8%8F-controls) |
| 🖼️ [Adding screenshots](#%EF%B8%8F-adding-screenshots) | ❓ [Questions](#-questions) | |

<br>

## 🚀 Quick start

1. **Download** this repository (green **Code** button → **Download ZIP**) or clone it.
2. **Double-click** `index.html`. It opens in Chrome, Edge or Firefox.

Or skip both steps and open the live globe: **https://zainknoman.github.io/T24-World/**

> [!NOTE]
> The globe loads three.js, d3 and GSAP from `cdn.jsdelivr.net`, so it needs an internet connection.

<br>

## 🗺️ Take the tour

<table>
<tr>
<td width="50%" valign="top">

### 1 · The globe
Every main module is a country. The more features a module has, the more land it owns. Zoomed out you see the prefix (**AA**, **CO**, **LC**); zoom in and the full name appears.

<img src="screenshots/1.Globe.png" alt="The globe with module prefixes" width="100%">

</td>
<td width="50%" valign="top">

### 2 · Open a module
Click a country. The camera flies in and the module panel slides in: its region, its size, what it does and its key applications, marked in gold on the map.

<img src="screenshots/4.AboutThisModule.png" alt="The module panel for Arrangement Architecture" width="100%">

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 3 · Landmarks and a day in the module
Further down the panel: what the module is known for, the modules it works with (pick one to travel there), and a business flow you can play step by step.

<img src="screenshots/4.2.Landmark-Flow.png" alt="Landmarks, trade routes and a day in the module" width="100%">

</td>
<td width="50%" valign="top">

### 4 · Sub-modules and applications
Inside the module, each sub-module is a shaded region with a dashed border, and every application is a point inside it. Bigger points have more fields; **gold** points are the key applications.

<img src="screenshots/3.ModuleDetails.png" alt="AA zoomed in with its sub-modules and applications" width="100%">

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 5 · Every sub-module in a list
The panel lists every sub-module with its applications and their field counts. Open one, or filter the module's applications by name.

<img src="screenshots/4.1.SubModules.png" alt="Sub-modules and applications of AA" width="100%">

</td>
<td width="50%" valign="top">

### 6 · An application
Click a point, a name in the panel, or search for it. You see its module and sub-module, which releases have it, what it is for (for key applications), and how many fields it has: mandatory, multi-value and new in R25.

<img src="screenshots/5.Application.png" alt="AA.ARRANGEMENT on the map with its panel" width="100%">

</td>
</tr>
</table>

<br>

## 🎨 The regions

Each business area is a continent with its own colour. Click a region in the legend to highlight it.

<img src="screenshots/2.Modules.png" alt="The regions legend" width="260" align="right">

| Region | Modules |
|---|---|
| ![Core](https://img.shields.io/badge/Core-7C8DB5?style=flat-square) | **ST** Static / System Tables · **EB** Enterprise Banking Core · **IC** Interest and Charges · **CR** Customer Relationship |
| ![Retail](https://img.shields.io/badge/Retail-6FAF9A?style=flat-square) | **AC** Accounts · **TT** Teller · **CQ** Cheques |
| ![Payments](https://img.shields.io/badge/Payments-D3A35F?style=flat-square) | **FT** Funds Transfer · **PP** Payments Hub |
| ![Lending](https://img.shields.io/badge/Lending-BE7F72?style=flat-square) | **AA** Arrangement Architecture · **LI** Limits · **CO** Collateral · **PD** Past Dues |
| ![Deposits](https://img.shields.io/badge/Deposits-97B56E?style=flat-square) | **LD** Loans and Deposits · **AZ** All-in-One Accounts |
| ![Treasury](https://img.shields.io/badge/Treasury-5FA6C0?style=flat-square) | **MM** Money Market · **FX** Foreign Exchange · **SW** Swaps · **ND** Non-Deliverable Forwards |
| ![Trade Finance](https://img.shields.io/badge/Trade_Finance-AE8CC4?style=flat-square) | **LC** Letters of Credit · **MD** Guarantees · **BL** Bills |
| ![Securities](https://img.shields.io/badge/Securities-CF8FA4?style=flat-square) | **SC** Securities · **SY** Structured Products |
| ![Reporting/Delivery](https://img.shields.io/badge/Reporting_%2F_Delivery-C8B57C?style=flat-square) | **DE** Delivery · **RE** Reporting and Consolidation |

<details>
<summary><b>📊 Applications and sub-modules per module</b> (click to open)</summary>
<br>

| Module | Sub-modules | Applications | | Module | Sub-modules | Applications |
|---|---:|---:|---|---|---:|---:|
| **PP** Payments Hub | 58 | 379 | | **LC** Letters of Credit | 5 | 18 |
| **SC** Securities | 38 | 215 | | **MD** Guarantees | 6 | 15 |
| **AA** Arrangement Architecture | 82 | 210 | | **BL** Bills | 1 | 15 |
| **EB** Enterprise Banking Core | 36 | 198 | | **CR** Customer Relationship | 3 | 12 |
| **AC** Accounts | 24 | 108 | | **RE** Reporting and Consolidation | 6 | 11 |
| **ST** Static / System Tables | 15 | 100 | | **CQ** Cheques | 4 | 10 |
| **DE** Delivery | 5 | 43 | | **TT** Teller | 4 | 7 |
| **LI** Limits | 10 | 38 | | **FX** Foreign Exchange | 4 | 6 |
| **IC** Interest and Charges | 3 | 35 | | **SW** Swaps | 2 | 5 |
| **CO** Collateral | 4 | 29 | | **FT** Funds Transfer | 3 | 4 |
| **SY** Structured Products | 6 | 19 | | **AZ** All-in-One Accounts | 2 | 4 |
| | | | | **LD** Loans and Deposits | 2 | 3 |
| | | | | **ND** Non-Deliverable Forwards | 2 | 3 |
| | | | | **MM** Money Market · **PD** Past Dues | 1 each | 2 each |

Sub-modules come from the JAR names: `AC_AccountOpening.jar` is the **Account Opening** sub-module of **AC**. Country sizes follow the hand-set feature counts, not these numbers.

</details>

<br>

## 🧩 How it fits together

```mermaid
flowchart LR
    G(["🌍 Globe"]) -->|click a country| M["🏳️ Module<br/>features · key applications · a day in the module"]
    M -->|zoom in| S["🗺️ Sub-module<br/>a region of the module"]
    S -->|click a point| A["📍 Application"]
    A --> H["📋 Size<br/>fields · mandatory · multi-value · new in R25"]
    G -.->|search| A

    style G fill:#0B1530,stroke:#8FD3FF,color:#E9EEF7
    style M fill:#15426E,stroke:#8FD3FF,color:#E9EEF7
    style S fill:#BE7F72,stroke:#0B1530,color:#0B1530
    style A fill:#FFE7A3,stroke:#0B1530,color:#0B1530
    style H fill:#7FD3A0,stroke:#0B1530,color:#0B1530
```

<br>

## 🔄 Refreshing the data

The globe is generated by the **Temenos Skills** project from its knowledge databases:

```mermaid
flowchart LR
    J["📦 R23 JARs<br/>INSERTS/I_F.*"] --> K[("🗄️ Knowledge DBs<br/>R23 + R25")]
    R["🏦 R25 Model Bank"] --> K
    K --> B1["build_globe.py --public"] --> O1["🌍 index.html"]

    style K fill:#15426E,stroke:#8FD3FF,color:#E9EEF7
    style O1 fill:#0B1530,stroke:#8FD3FF,color:#E9EEF7
```

<details>
<summary><b>🛠️ Rebuild and publish</b> (click to open)</summary>
<br>

In the Temenos Skills project:

```bash
cp Transact-Globe.html ../T24-World/index.html
py -3 pipeline/build_globe.py --page ../T24-World/index.html --public   # map and counts only
```

Then commit and push this repository. `--public` keeps modules, sub-modules, application names and field counts, and leaves out field names, descriptions and everything else from the knowledge base.

> [!NOTE]
> The module descriptions, key applications and business flows on the globe are hand-written summaries.

</details>

<br>

## ⌨️ Controls

| Do this | To |
|---|---|
| 🖱️ **Drag** | Turn the globe |
| 🖲️ **Scroll** or pinch | Zoom in and out |
| 👆 **Click** a country | Open the module |
| 👆 **Click** a point or its name | Open the application |
| 👆 **Click** inside a module, away from a point | Show that sub-module in the panel |
| ⌨️ **Esc** | Go back: application → module → globe |
| ⌨️ **↑ ↓ Enter** in the search box | Pick a result |

The globe turns by itself after a few seconds without input. Modules you open are stamped **VISITED**, and the counter remembers them in your browser.

<br>

## 🖼️ Adding screenshots

The screenshots live in the [`screenshots/`](screenshots/) folder.

<details>
<summary><b>Add or replace a screenshot</b> (click to open)</summary>
<br>

1. Take the screenshot (on Windows: <kbd>Win</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd>).
2. Save it in `screenshots/`, for example `screenshots/7.Search.png`.
3. In this file, point the image's `src="..."` at it: `src="screenshots/7.Search.png"`.

</details>

<br>

## ❓ Questions

<details>
<summary><b>Do I need the Temenos Skills project to open the globe?</b></summary>
<br>
No. All the data is inside `index.html`. You only need the Temenos Skills project to rebuild it with newer data.
</details>

<details>
<summary><b>Why is a small module like FT so large on the globe?</b></summary>
<br>
Country sizes follow a hand-set feature count for each module, not the number of applications. FT does a lot with only a few applications.
</details>

<details>
<summary><b>Why can't I see each application's fields?</b></summary>
<br>
This public edition shows the shape of Transact: where each application belongs and how big it is. Field names and help text come from licensed Temenos software and are not published here.
</details>

<details>
<summary><b>Where is it hosted?</b></summary>
<br>
On GitHub Pages, straight from the <code>main</code> branch: <a href="https://zainknoman.github.io/T24-World/">zainknoman.github.io/T24-World</a>.
</details>

<br>

---

<div align="center">

<sub>An independent learning project. Not made, endorsed or supported by Temenos. Temenos, T24 and Transact are trademarks of Temenos AG.</sub>

</div>
