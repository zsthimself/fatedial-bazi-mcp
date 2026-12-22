# FateDial BaZi MCP Server

[![npm version](https://img.shields.io/npm/v/fatedial-bazi-mcp.svg)](https://www.npmjs.com/package/fatedial-bazi-mcp)
[![GitHub](https://img.shields.io/badge/GitHub-zsthimself%2Ffatedial--bazi--mcp-181717.svg)](https://github.com/zsthimself/fatedial-bazi-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-stdio%20JSON--RPC%202.0-2b6cb0.svg)](https://fatedial.com/developers/bazi-mcp)
[![Node](https://img.shields.io/badge/node-%3E%3D18-339933.svg)](https://nodejs.org)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-zsthimself-fatedial-bazi-mcp-5d4ab26c/badge.svg)](https://www.tensorblock.co/mcp/servers/github-zsthimself-fatedial-bazi-mcp-5d4ab26c)

**Deterministic Chinese calendar tools for AI assistants.** `fatedial-bazi-mcp` is a free, MIT-licensed Model Context Protocol (MCP) server that gives Claude Desktop, Cursor, Windsurf, VS Code, Cline and any MCP-compatible client **six calculation-first tools** — Four Pillars (BaZi), life K-line, Ziwei Doushu, Chinese almanac, BaZi compatibility, and 2027 Tai Sui & lucky colors.

Every result is computed locally from the open-source [tyme4ts](https://github.com/6tail/tyme4ts) ephemeris, exact 24 Solar Term boundaries, historical Daylight Saving Time, and the Meeus/NOAA Equation of Time. **The model never guesses a stem, branch, or solar-term date.** No API keys, no accounts, no network calls.

- Source code (MIT): **[zsthimself/fatedial-bazi-mcp on GitHub](https://github.com/zsthimself/fatedial-bazi-mcp)**
- Documentation & web tools: **[FateDial BaZi MCP Server guide](https://fatedial.com/developers/bazi-mcp)**
- Free browser calculators: **[FateDial BaZi Calculator](https://fatedial.com/)**

---

## Why Calculation-First?

Large language models are fluent in BaZi vocabulary and unreliable at the actual calendar math. Ask a model to "calculate the Four Pillars for 18 August 1992, 10:30 in Taipei" and it will often:

- use the Lunar New Year or a fixed February 4 date instead of the exact **LiChun (Start of Spring)** instant,
- skip **True Solar Time** (longitude offset + Equation of Time), which can move the Day or Hour Pillar,
- miss historical **Daylight Saving Time** (for example China 1986–1991),
- invent Ten Gods, hidden stems, NaYin, or DaYun start ages.

This MCP server replaces guesswork with a deterministic engine. The same birth inputs always return the exact same pillars, Ten Gods, hidden stems, NaYin, Twelve Life Stages, Xun Kong, five-element weights, and 10-year DaYun cycles. The model's job is to explain and reflect — not to compute.

---

## The 6 Deterministic Tools

| Tool | What it returns | Free web version |
| --- | --- | --- |
| `calculate_bazi_chart` | Four Pillars, Ten Gods, hidden stems, NaYin, Twelve Life Stages, Xun Kong, five-element distribution, 10-year DaYun cycles, True Solar Time correction | [BaZi Calculator](https://fatedial.com/) |
| `calculate_life_kline` | Deterministic OHLC life K-line for every historical year through 2026, ranked calibration turning points, locked 2027–2036 decade preview | [BaZi Life K-Line chart](https://fatedial.com/bazi-life-kline) |
| `calculate_ziwei_chart` | 12 palaces, 14 major stars, auxiliary stars, five-element bureau, life/body masters, birth-year Four Transformations, DaXian sequence | [Ziwei Doushu calculator](https://fatedial.com/ziwei-doushu-calculator) |
| `check_chinese_almanac` | Lunar date, Year/Month/Day pillars, solar terms, auspicious & avoid activities, clash zodiac, 12 Day Officers, 28 Mansions, PengZu, 12 auspicious-hour slots | [Chinese Almanac (Tong Shu)](https://fatedial.com/chinese-almanac) |
| `check_bazi_compatibility` | Day Master stem relation, cross-chart branch harmonies & clashes, five-element overlap and complement score, transparent dimension scores | [BaZi compatibility calculator](https://fatedial.com/bazi-compatibility-calculator) |
| `check_2027_tai_sui_and_zodiac` | 2027 Ding-Wei Fire Goat Tai Sui tier (Zhi / Chong / Xing & Po / Hai / He / Neutral), branch relations, 2027 lucky colors and colors to avoid | [2027 Tai Sui zodiac guide](https://fatedial.com/2027-tai-sui-zodiac) |

Every tool response includes a `web_url` deep link so users can open the matching visual calculator — for example the [BaZi Life K-Line chart](https://fatedial.com/bazi-life-kline), the [sample BaZi report](https://fatedial.com/sample-bazi-report), or the one-time [report passes](https://fatedial.com/pricing).

---

## Quick Start

```bash
# Recommended — runs straight from the public GitHub repo (no install step)
npx -y fatedial-bazi-mcp

# npm alias (same package, available once @fatedial/bazi-mcp is published to npm)
npx -y fatedial-bazi-mcp

# Or install globally from npm and use the binary
npm install -g fatedial-bazi-mcp
fatedial-bazi-mcp
```

Useful flags:

```bash
fatedial-bazi-mcp --version      # print package version
fatedial-bazi-mcp --help         # usage + tool list
fatedial-bazi-mcp --list-tools   # print the 6 tool definitions as JSON
```

The server speaks **standard MCP stdio JSON-RPC 2.0** (newline-delimited messages): `initialize`, `notifications/initialized`, `ping`, `tools/list`, and `tools/call`. Protocol versions `2025-06-18`, `2025-03-26`, and `2024-11-05` are negotiated automatically.

---

## Client Configuration

> Every config below uses the GitHub spec `github:zsthimself/fatedial-bazi-mcp` so it runs today. Once `fatedial-bazi-mcp` is published to npm, you can swap it for the npm alias `fatedial-bazi-mcp` in any block.

### Claude Desktop

`claude_desktop_config.json` (macOS: `~/Library/Application Support/Claude/`, Windows: `%APPDATA%\Claude\`):

```json
{
  "mcpServers": {
    "fatedial-bazi": {
      "command": "npx",
      "args": ["-y", "github:zsthimself/fatedial-bazi-mcp"]
    }
  }
}
```

### Cursor

`.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "fatedial-bazi": {
      "command": "npx",
      "args": ["-y", "github:zsthimself/fatedial-bazi-mcp"]
    }
  }
}
```

### Windsurf

`~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "fatedial-bazi": {
      "command": "npx",
      "args": ["-y", "github:zsthimself/fatedial-bazi-mcp"]
    }
  }
}
```

### VS Code (Copilot Chat / MCP)

`.vscode/mcp.json`:

```json
{
  "servers": {
    "fatedial-bazi": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "github:zsthimself/fatedial-bazi-mcp"]
    }
  }
}
```

### Cline

`cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "fatedial-bazi": {
      "command": "npx",
      "args": ["-y", "github:zsthimself/fatedial-bazi-mcp"]
    }
  }
}
```

> **Windows tip:** if your client cannot find `npx` directly, use `"command": "cmd"` with `"args": ["/c", "npx", "-y", "github:zsthimself/fatedial-bazi-mcp"]`.

---

## Tool Reference

### 1. `calculate_bazi_chart`

Computes the full Four Pillars chart from a Gregorian birth date, clock time, gender, and birth-place time zone/longitude.

**Input**

```json
{
  "year": 1992,
  "month": 8,
  "day": 18,
  "hour": 10,
  "minute": 30,
  "gender": "male",
  "timeZone": "Asia/Taipei",
  "longitude": 121.5654,
  "useTrueSolarTime": true,
  "ziHourRule": "late-zi-next-day"
}
```

| Field | Type | Notes |
| --- | --- | --- |
| `year` | integer | 1900–2100 (Gregorian) |
| `month` / `day` | integer | Validated against the real calendar (leap years included) |
| `hour` / `minute` / `second` | integer | Clock time; `minute` and `second` default to 0 |
| `gender` | `"male"` \| `"female"` | Decides DaYun direction |
| `timeZone` | string | IANA zone, default `"Asia/Shanghai"` |
| `longitude` | number | Decimal degrees east-positive, default `120` |
| `useTrueSolarTime` | boolean | Applies longitude offset + Equation of Time, default `false` |
| `ziHourRule` | string | `"late-zi-next-day"` (default) or `"late-zi-same-day"` |

**Output (excerpt)**

```json
{
  "tool": "calculate_bazi_chart",
  "web_url": "https://fatedial.com/",
  "four_pillars": "壬申 戊申 丙寅 癸巳",
  "day_master": { "char": "丙", "pinyin": "Bing", "element": "fire", "polarity": "yang" },
  "zodiac_by_lichun": { "zh": "猴", "en": "Monkey" },
  "element_counts": { "wood": 1, "fire": 2, "earth": 1, "metal": 2, "water": 2 },
  "weighted_elements": { "wood": 0.6, "fire": 1.9, "earth": 1.4, "metal": 1.5, "water": 2.6 },
  "solar_time": {
    "totalCorrectionMinutes": 2.42,
    "trueSolarTime": { "year": 1992, "month": 8, "day": 18, "hour": 10, "minute": 32, "second": 24 },
    "isDstActive": false
  },
  "da_yun": {
    "isForward": true,
    "cycles": [
      { "index": 1, "ganZhi": "己酉", "startAge": 8, "endAge": 17, "startYear": 1999, "endYear": 2008, "tenGod": "伤官" }
    ]
  }
}
```

Each pillar carries `ganZhi`, stem/branch metadata, `tenGod`, `hiddenStems` (main / middle / residual with Ten Gods), `naYin`, `twelveStage`, and `xunKong`. Visual version: [FateDial BaZi Calculator](https://fatedial.com/).

### 2. `calculate_life_kline`

Accepts the same birth fields as `calculate_bazi_chart`, plus `calibration_count` (1–4, default 3).

Returns:

- `past_years` — every historical year through 2026 with `open`, `high`, `low`, `close`, `trend`, `da_yun_pinyin`, `is_da_yun_transition`, `harmony_count`, `tension_count`, `tags`, and a plain-language `note` (English, CJK-free).
- `calibration_points` — 1–4 ranked historical turning points for self-calibration.
- `future_decade` — the locked 2027–2036 preview descriptor with `unlock_url` and `sample_report_url`.

**Output (excerpt)**

```json
{
  "tool": "calculate_life_kline",
  "web_url": "https://fatedial.com/bazi-life-kline",
  "sample_report_url": "https://fatedial.com/sample-bazi-report",
  "four_pillars_pinyin": "Ren-Shen · Wu-Shen · Bing-Yin · Gui-Si",
  "strength": { "tier": "weak", "supportPct": 31, "balancingElements": ["wood", "fire"] },
  "past_years": [
    {
      "year": 2026, "age": 34, "gan_zhi_pinyin": "Bing-Wu", "da_yun_pinyin": "Xin-Hai",
      "open": 54, "high": 65, "low": 51, "close": 60, "trend": "up", "era": "past"
    }
  ],
  "calibration_points": [
    { "year": 2019, "age": 27, "gan_zhi_pinyin": "Ji-Hai", "headline": "2019 (Ji-Hai) · DaYun Cycle Shift" }
  ],
  "future_decade": {
    "start_year": 2027, "end_year": 2036, "year_count": 10, "locked": true,
    "unlock_url": "https://fatedial.com/bazi-life-kline",
    "sample_report_url": "https://fatedial.com/sample-bazi-report"
  }
}
```

Explore the interactive [BaZi Life K-Line chart](https://fatedial.com/bazi-life-kline) or read the public [7-chapter sample BaZi report](https://fatedial.com/sample-bazi-report).

### 3. `calculate_ziwei_chart`

**Input:** `{ "year": 1992, "month": 8, "day": 18, "hourSlot": 5, "gender": "male" }` — optional `calendarType: "solar" | "lunar"` (with `isLeapMonth` for lunar dates). `hourSlot` runs 0 (Early Zi 00:00–00:59) through 11 (Hai 21:00–22:59) to 12 (Late Zi 23:00–23:59, rolls to the next day).

**Output:** 12 palaces (`palaces`), 14 major stars and auxiliary stars placed per palace, `bureau` (five-element bureau), `life_palace`, `body_palace`, `life_master`, `body_master`, `four_transformations` (birth-year Hua Lu / Quan / Ke / Ji), and `da_xian_sequence`.

```json
{
  "tool": "calculate_ziwei_chart",
  "web_url": "https://fatedial.com/ziwei-doushu-calculator",
  "bureau": { "num": 4, "element": "metal", "en": "Metal 4th Bureau (Jin Si Ju)" },
  "four_transformations": [{ "type": "lu", "starEn": "Blessing Beam", "palaceEn": "Life Palace" }]
}
```

Visual version: [Ziwei Doushu calculator](https://fatedial.com/ziwei-doushu-calculator).

### 4. `check_chinese_almanac`

**Input:** `{ "date": "2027-02-06" }` or `{ "year": 2027, "month": 2, "day": 6 }` (1900–2100).

**Output:** lunar date, Year/Month/Day pillars, current & next solar term, `recommends`, `avoids`, `clash`, `evil_direction`, `duty` (12 Day Officers), `twelve_star`, `twenty_eight_star`, `peng_zu`, `directions`, and `auspicious_hours` (12 two-hour slots with ecliptic luck).

```json
{
  "tool": "check_chinese_almanac",
  "web_url": "https://fatedial.com/chinese-almanac",
  "date": "2027-02-06",
  "lunar": { "labelEn": "Lunar Month 1, Day 1 (丁未 Goat)" },
  "auspicious_hour_count": 6
}
```

Visual version: [Chinese Almanac (Tong Shu)](https://fatedial.com/chinese-almanac).

### 5. `check_bazi_compatibility`

**Input:**

```json
{
  "person_a": { "year": 1992, "month": 8, "day": 18, "hour": 10, "gender": "male", "timeZone": "Asia/Taipei" },
  "person_b": { "year": 1994, "month": 3, "day": 5, "hour": 14, "gender": "female", "timeZone": "Asia/Taipei" }
}
```

Omit `hour` when the birth time is unknown — the engine then compares three-pillar charts honestly and sets `hourUnknownNote` instead of inventing an Hour Pillar.

**Output:** `dayMasterStemRelation`, `dayBranchRelations`, `crossRelations`, `elementOverlap`, `elementComplementPct`, `dayMasterScore`, `elementScore`, `branchScore`, `overallPct` (Day Master 30% + Branch 35% + Elements 35%), `dimensions`, `tierLabel`, and `reflectionTips`. The scoring is symmetric: swapping `person_a` and `person_b` yields the same `overallPct`.

Visual version: [BaZi compatibility calculator](https://fatedial.com/bazi-compatibility-calculator).

### 6. `check_2027_tai_sui_and_zodiac`

**Input:** `{ "birth_year": 1991 }` (1900–2035) or `{ "zodiac": "Goat" }`.

**Output:** the 2027 Ding-Wei Fire Goat year context, `tai_sui` (tier, category keys, branch relations, headline, summary, advice, profile URL) and `lucky_colors` (lucky element, lucky colors, colors to avoid, wearing tips).

```json
{
  "tool": "check_2027_tai_sui_and_zodiac",
  "web_url": "https://fatedial.com/2027-tai-sui-zodiac",
  "year_gan_zhi_pinyin": "Ding-Wei",
  "year_element_animal": "Fire Goat",
  "tai_sui": { "tier": "zhi", "tierLabelEn": "Zhi Tai Sui — Year Branch Match (Ben Ming Nian)" },
  "lucky_colors": {
    "luckyElement": "fire",
    "luckyColors": ["Crimson", "Coral Red", "Warm Scarlet"],
    "avoidElement": "wood",
    "avoidColors": ["Jade Green", "Forest Green", "Bamboo Green"]
  }
}
```

Visual versions: [2027 Tai Sui zodiac guide](https://fatedial.com/2027-tai-sui-zodiac) and [2027 lucky colors by zodiac](https://fatedial.com/lucky-colors-2027-chinese-zodiac).

---

## Error Handling

Tool execution errors never crash the transport. Invalid inputs return a normal MCP tool result with `isError: true` and a structured payload:

```json
{
  "content": [{ "type": "text", "text": "{\n  \"isError\": true,\n  \"error\": {\n    \"code\": \"invalid_input\",\n    \"message\": \"Field \\\"year\\\" must be between 1900 and 2100 (received 1899).\"\n  }\n}" }],
  "structuredContent": {
    "isError": true,
    "error": { "code": "invalid_input", "message": "Field \"year\" must be between 1900 and 2100 (received 1899)." }
  },
  "isError": true
}
```

Guarded inputs include: year bounds (1900–2100 for BaZi/almanac/Ziwei, 1900–2035 for 2027 Tai Sui), real calendar dates (for example `2027-02-30` is rejected), integer-only fields, IANA time zones, enum values, `hourSlot` 0–12, and `calibration_count` 1–4. Unknown tools return `code: "unknown_tool"`. Unknown JSON-RPC methods return a standard `-32601` error, and notifications never receive a response.

---

## Privacy & Runtime

- **Local only:** all calculations run inside the spawned Node process. The server makes no network requests, stores nothing, and collects no telemetry.
- **Zero runtime dependencies:** `dist/cli.js` bundles the engine, so `npx -y fatedial-bazi-mcp` runs from a single small package (npm alias: `fatedial-bazi-mcp` once published).
- **Node.js ≥ 18** is required.
- **No API keys or accounts.**

---

## Development

```bash
# Clone the public repository
git clone https://github.com/zsthimself/fatedial-bazi-mcp.git

# From the FateDial repository root
node packages/bazi-mcp/build.mjs        # bundles src/cli.ts + src/index.ts into dist/
npx tsc -p packages/bazi-mcp/tsconfig.json --noEmit
node packages/bazi-mcp/dist/cli.js --list-tools
```

The package reuses the shared deterministic engine in `src/lib/bazi/` (same code that powers the browser calculators), so MCP results and web results are always identical.

---

## Disclaimer

FateDial provides **traditional cultural calendar calculation and AI-assisted self-reflection for entertainment only**. Nothing in this package is medical, legal, financial, or investment advice, and no outcome is guaranteed. Traditional calendar relationships describe cultural structures — not certain events. Please use the tools as a reflective framework, not as a decision-making oracle.

## License

[MIT](LICENSE) © FateDial — source at [zsthimself/fatedial-bazi-mcp](https://github.com/zsthimself/fatedial-bazi-mcp)
