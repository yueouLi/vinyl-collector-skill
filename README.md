# AI Vinyl Collector Skill

> An AI-powered assistant system for identifying, evaluating, and supporting the sale of used vinyl records in the German and European second-hand market.

**Language:** [English](#english) · [Deutsch](#deutsch) · [中文](#中文)

---

## English

### Overview

The **AI Vinyl Collector Skill** is an AI-driven support system designed to help private sellers, collectors, and second-hand dealers identify used vinyl records, assess their condition and rarity, determine fair market prices, and generate professional sales listings.

The project addresses a key problem: **valuing used vinyl records requires deep expert knowledge.** Even experienced collectors struggle with accurate pressings identification, collector value assessment, and strategic pricing—especially when selling online.

### Project Goals

**Primary Objectives:**
- Extract key metadata from vinyl record images (artist, album, label, catalog number, condition)
- Cross-reference with **Discogs** and similar databases to identify pressing variants
- Assess condition and completeness using a structured framework
- Derive market-based price ranges for different markets (DE, EU, US)
- Generate professional German-language sales listings
- Build an MVP demonstrating the end-to-end workflow

### Project Components

#### 📋 Documentation
- **`docs/01_Projektsteckbrief.md`** — Full project brief (German)
  - Problem statement, scope, assumptions, risks, deliverables
  - Clear MVP focus and next steps
  
- **`docs/catalog_cn.md`** — Vinyl collection catalog (Chinese)
  - 39 detailed record entries with metadata, era, estimated value
  - High-value items highlighted (Signed De Bläck Fööss, Pink Floyd, David Bowie)
  
- **`docs/catalog_de.md`** — Vinyl collection catalog (German)
  - Same catalog in German for DE/AT/CH market context

#### 🎵 Catalog
- **`catalog/images/`** — 92 high-resolution photos of vinyl records
  - Cover shots, label/matrix details, condition documentation
  - IMG_7389–IMG_7480 (organized by imaging date)

#### 💻 Prototype
- **`prototype/`** — Reserved for implementation
  - Future skill code, API integrations, prompt templates
  - Discogs API client, condition assessment logic, listing generator

### Key Insights from the Collection

**Overview by Genre:**

| Category | Count | Est. Value Range |
|----------|-------|-----------------|
| Classical | 11 | €3–30 |
| Film Score | 2 | €8–20 |
| International Rock/Pop | 11 | €5–60 |
| German Pop/NDW | 3 | €5–35 |
| Cologne Rock (BAP) | 6 | €8–25 |
| De Bläck Fööss | 2 | €5–60 |
| Compilations/Other | 4 | €3–12 |

**Most Valuable Records:**
1. 🥇 **De Bläck Fööss – Mer han 'nen Deckel** (Signed Cover) → €20–60+
2. 🥈 **Pink Floyd – Wish You Were Here** (German Harvest Pressing) → €20–60
3. 🥉 **David Bowie – Scary Monsters** (RCA Germany) → €20–50
4. **Karat – Albatros** (DDR/East German Pressing) → €15–40
5. **Tanz mit dem Herzen** (Contains Kraftwerk + Grauzone) → €15–35

### Prototype Concept

The planned **MVP Workflow** follows this logic:

```
1. INPUT: Vinyl record photos (cover, label, matrix, condition)
   ↓
2. EXTRACT: Metadata (artist, album, label, catalog number)
   ↓
3. IDENTIFY: Search Discogs for pressing variants
   ↓
4. ASSESS: Condition (Mint/Near Mint/Very Good/Good/Fair/Poor)
            Completeness (all inserts, gatefold, booklet)
   ↓
5. PRICE: Derive market range based on:
           - Pressing variant
           - Condition
           - Current market demand (Discogs prices)
           - Regional market (DE, EU, US)
   ↓
6. RECOMMEND: Sales strategy & platform choice
              (eBay, Discogs, Vinted, local marketplace)
   ↓
7. OUTPUT: Professional sales listing in German
```

### Use Case Example

**Input:**
- User uploads photos of a David Bowie "Scary Monsters" vinyl record

**Output:**
```
Titel: David Bowie – Scary Monsters and Super Creeps (1980, Deutsche RCA-Presswerk)
Beschreibung: 
Originale deutsche Erstpressung der Landmark-LP "Scary Monsters" von 1980, 
Katalognummer [X], guter bis sehr guter Zustand. Gatefold-Cover mit Original-Innenlabel. 
Enthält die Hit-Singles "Ashes to Ashes" und "Fashion".

Zustandsbewertung: Very Good+ (Schallplatte), Very Good (Cover)
Schätzwert: €25–45
Empfehlung: Discogs (€30–40) oder eBay.de (€35–50 mit Auktion)
```

### Technical Integration (Planned)

- **Vision API** (Claude Opus): Image analysis & metadata extraction
- **Discogs API**: Variant identification, pricing reference
- **LLM-based Assessment**: Structured condition evaluation
- **Prompt Chain**: End-to-end workflow orchestration
- **Output Format**: Structured JSON + Markdown sales templates

### Risks & Limitations (MVP Phase)

- **Image Quality:** Blurry/incomplete photos reduce accuracy
- **Condition Assessment:** Some factors (surface noise, wear) only detectable by listening
- **Market Volatility:** Prices fluctuate; recommendations are indicative only
- **Data Availability:** Discogs coverage varies by pressing; rare editions may lack data
- **Regional Variation:** German/European pricing ≠ US/Global pricing

**Not in MVP Scope:**
- Automatic posting to sales platforms
- Audio quality analysis
- Legal/guaranteed value certification
- Mobile app
- Comprehensive financial model

### Next Steps

1. ✅ Validate Discogs API access & data structure
2. ✅ Define structured input/output fields
3. 🔄 Build MVP prototype with test set (10–15 records)
4. 🔄 Develop & validate condition assessment framework
5. 🔄 Implement price derivation logic
6. 🔄 Test listing generation quality
7. 📋 Gather feedback from collectors & dealers
8. 📈 Plan Phase 2 (marketplace integration, collection management)

### How to Contribute

- **Test the catalog:** Do these price estimates match current Discogs/eBay prices?
- **Suggest improvements:** How should condition be assessed differently?
- **Report errors:** Found factual mistakes in the record data?
- **Propose features:** What would make this tool more useful for your workflow?

Please open an issue or contact the project maintainer.

---

## Deutsch

### Übersicht

Der **AI Vinyl Collector Skill** ist ein KI-gestütztes Assistenzsystem zur Unterstützung von Privatverkäufern, Sammlern und Second-Hand-Händlern bei der Identifikation, Bewertung und verkaufsorientierten Aufbereitung von gebrauchten Schallplatten.

Das Projekt adressiert ein zentrales Problem: **Die Bewertung von gebrauchten Schallplatten erfordert tiefes Expertenwissen.** Auch erfahrene Sammler haben oft Schwierigkeiten, Pressungsvarianten genau zu identifizieren, Sammlerwert zu bestimmen und strategisch sinnvolle Preise zu setzen – besonders beim Online-Verkauf.

### Projektziele

**Hauptziele:**
- Metadaten aus Schallplattenbildern extrahieren (Künstler, Album, Label, Katalognummer)
- Discogs und ähnliche Datenbanken nutzen, um Pressungsvarianten zu identifizieren
- Zustand und Vollständigkeit systematisch einschätzen
- Marktgerechte Preisintervalle ableiten (DE, EU, US)
- Professionelle deutschsprachige Verkaufslistings generieren
- MVP zur Demonstration des End-to-End-Workflows entwickeln

### Projektbestandteile

Siehe oben unter **Project Components** (Struktur ist identisch)

### Sammlung im Überblick

Die Nachlass-Sammlung umfasst ca. 40 Schallplatten mit Schwerpunkt auf:
- **Deutsche Klassik** (Beethoven, Mahler, Bach, Wagner, Schubert)
- **Kölner Rock** (BAP, De Bläck Fööss)
- **Filmmusik** (Francis Lai, David Hamilton Films)
- **Internationale Pop/Rock** (Pink Floyd, David Bowie, Blondie, Boston, Karat)
- **NDW & Elektronik** (Kraftwerk, Grauzone)
- **Spezialgravierendes:** Signierte Covers, DDR-Pressungen, First Editions

**Wertvollste Stücke:**
1. De Bläck Fööss – Mer han 'nen Deckel (signierte Gatefold) — €20–60+
2. Pink Floyd – Wish You Were Here (HMV/Harvest) — €20–60
3. David Bowie – Scary Monsters (RCA Deutschland) — €20–50

### Lizenz

Dieses Projekt steht unter **CC-BY-4.0** (Dokumentation) und wird zu Demonstrationszwecken bereitgestellt. Die darin enthaltenen Schallplatten sind privates Eigentum; Bilder dienen der Katalogisierung und Archivierung.

---

## 中文

### 项目概述

**AI Vinyl Collector Skill** 是一个基于人工智能的黑胶唱片识别、评估和销售支持系统，专为个人卖家、收藏家和二手音像商设计。

核心问题：**评估二手黑胶唱片的价值需要深厚的专业知识。** 即使是经验丰富的收藏家，也很难准确识别压制版本、确定收藏价值和制定合理的定价策略——尤其是在网络销售时。

### 项目目标

**主要目标：**
- 从黑胶照片中提取关键元数据（艺术家、专辑、标签、编号）
- 利用 Discogs 数据库识别压制变体
- 系统性评估唱片状况和完整性
- 推导市场价格区间
- 生成专业的销售列表（德语/英语）
- 开发 MVP 演示端到端工作流

### 收藏概览

本收藏包含约 40 张黑胶唱片，侧重于：

| 类别 | 数量 | 估价范围 |
|-----|-----|--------|
| 古典音乐 | 11 | €3–30 |
| 电影原声 | 2 | €8–20 |
| 国际摇滚/流行 | 11 | €5–60 |
| 德国摇滚/NDW | 3 | €5–35 |
| 科隆摇滚 (BAP) | 6 | €8–25 |
| De Bläck Fööss | 2 | €5–60 |
| 合辑/其他 | 4 | €3–12 |

**最有价值的 5 张：**
1. 🥇 De Bläck Fööss – Mer han 'nen Deckel（**有签名**）— €20–60+
2. 🥈 Pink Floyd – Wish You Were Here — €20–60
3. 🥉 David Bowie – Scary Monsters — €20–50
4. Karat – Albatros（东德压制）— €15–40
5. Tanz mit dem Herzen（含 Kraftwerk + Grauzone）— €15–35

### 如何使用本仓库

- **`docs/`** — 查看详细项目规划（德语项目书）和完整的黑胶目录（中英德三语）
- **`catalog/images/`** — 浏览所有 92 张高清照片
- **`prototype/`** — 查看/参与代码实现（将来）

### 许可证

本项目文档采用 **CC-BY-4.0** 许可，所有黑胶照片供目录和学术用途使用。

---

## 📧 Contact

**Project Lead:** Li Yueou (@yueouLi)  
**Status:** MVP Planning Phase  
**Last Updated:** April 2026

---

**🎵 A project to bring order to the chaos of vinyl collecting and make expert knowledge accessible to everyone.**
