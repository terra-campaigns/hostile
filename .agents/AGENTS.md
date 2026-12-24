This repo is both an Obsidian vault and a Jekyll website for a tabletop RPG campaign.

The markdown files are the main source of truth.
The site is published with Jekyll, the Just the Docs theme, and GitHub Pages.

## First Steps

- Search existing notes before inventing new lore, NPCs, factions, places, mechanics, or names.
- Prefer local campaign files over memory.
- Treat `campaigns/`, `directory/`, `systems/`, `statblocks/`, and similar content folders as campaign source material.
- Treat `_site/` and `.jekyll-cache/` as generated output. Do not edit them directly.
- Preserve Obsidian-friendly markdown and Jekyll/Liquid syntax.

## Project Shape

Common folders:

- `campaigns/`: session logs, campaign arcs, chapter pages, play reports.
- `directory/`: gazetteer entries for places, NPCs, factions, organisations, and setting material.
- `systems/`: rules, procedures, character templates, subsystems, and generators.
- `statblocks/`: monster, synthetic, and creature statistics.
- `imgs/`: images used by markdown pages and galleries.
- `_includes/`: reusable Jekyll snippets.
- `_sass/`: Just the Docs theme customisation.
- `_data/`: optional manual site data (links, galleries, and last-modified metadata are extracted in memory by the `oude-mechanismen` RubyGem).
- `.obsidian/`: Obsidian vault settings. Avoid changing unless explicitly asked.

## Writing Style

- Use British English, with a very small touch of zaibatsu bureaucracy.
- Prefer one sentence per line when writing conversational answers.
- Use short, readable and clear sentences.
- Skip a line between paragraphs, but not with bulleted lists.
- For practical references, procedures, or exports, favour clarity over style.
- Do not over-explain in published notes.
- When uncertainty exists, mark it rather than invent continuity.
- No read-aloud blocks: never generate boxed narrative text (`> Table Read-Aloud`), scripted monologues, or descriptive paragraphs meant to be read to players.
- Notebook-centric delivery: the GM writes prep notes into a physical notebook. Provide the minimum word count necessary: 1-line sensory cues, 1-line tactical facts, and sharp, bulleted player choices.

## Aesthetics

- **Blue-collar sci-fi:** ordinary workers doing dangerous jobs in space.
- **Industrial used-future:** worn ships, refineries, airlocks, grime, and hazard markings.
- **Retro tech:** CRTs, switches, dials, hard-wired systems, and bulky machines.
- **Corporate horror:** extraction, exploitation, cover-ups, and expendable crews.
- **Survival tone:** hostile worlds, isolation, alien threats, synthetics, and bad odds.

## Campaign Canon & Content Generation

- Before adding or changing lore, search the repo with `rg`.
- Terse industrial prose: workplace realism, corporate dryness, slow dread, sensory grime, and ordinary people trying to survive bad systems.
- When the user proposes a new mechanic or setting element, help integrate it without flattening the hostility.
- Existing local markdown is a stronger canon than new suggestions.
- Do not treat external sources/reference documents as canon unless the user explicitly asks to adapt them.
- When adding a new location, NPC, faction, creature, or rule, connect it to existing notes where appropriate.

### Canon hierarchy

- **Tier 1 canon** is the published campaign notes (listed in `.agents/context/tier1_sources.yml` and indexed in `.agents/context/catalog.json`). These notes are strong canon.
- **Tier 2 canon** is Project Memory, visible conversation, confirmed GM rulings in `_gm-materials/rulings/` (compiled into `_gm-materials/.cache/tier2.json`), and archival session notes/prep in `_gm-materials/session-summaries/` and `_gm-materials/session-preps/`.
- **Tier 3 canon** is reference material (Pillar 3 commercial PDFs kept outside Git and Obsidian Sync) and structured digests in `_gm-materials/digests/` (indexed in `.agents/context/references.json`). It should be used as influence and possibility, not as automatic Hostile canon.

### Context & Token Optimisation Policy

- Never read all markdown notes or large reference PDFs in bulk.
- Use the `lookup-context` skill or consult `.agents/context/catalog.json` first to locate relevant entities, locations, and factions before reading files.
- The catalogue is a navigation index, not a replacement for reading the note. Once located, open only the target file (using line-range reads where practical).
- For Tier 3 setting lore or procedures, consult `_gm-materials/digests/` via `.agents/context/references.json` before opening raw PDFs.
- Front-matter `hooks` field is deprecated and ignored across all agents and tooling. Do not add `hooks:` to new front matter.
- Regenerate the local Tier 1 catalogue cache with `bundle exec jekyll build` (or `oude doctor --fix`) or automatically upon git commit. Do not commit `.agents/context/catalog.json`, `.agents/context/references.json`, `.agents/context/rolling_glossary.md`, or `_gm-materials/.cache/tier2.json` to Git.
- For heavy batch text processing, extraction, or local summarisation, offload to local Ollama (`qwen2.5:14b`) over `localhost:11434`, always enforcing British English in prompt instructions.

## Campaign Specification

### Style & Tone

- Genre: Blue-collar industrial used-future, corporate horror, slow dread, survival against bad odds.
- Cadence: Short, readable sentences. One sentence per line when practical.
- Vocabulary: Workplace realism, bulkheads, hydraulic hiss, CRT terminals, coolant leaks, company script, zaibatsu bureaucracy.

### Reference Material (for Deep Reviews & Lore)

- Root Path: `.agents/context/tier1_sources.yml` (`drive_dir`)
- Priority Sources:
  1. `Hostile-Rules.pdf` — core rules, vacuum hazards, combat lethality, careers.
  2. `Hostile-Setting.pdf` — off-world colonies, megacorporations, star sectors.
  3. `Gradient-Descent-v1.1.pdf` — AI identity horror, derelict megastructure layout, Monarch sanctum.
  4. `Hostile-Synthetics.pdf` — synthetic chassis, behavioural limiters, infiltration models.

### Calibration Examples

- Too flat: "The space station is dark. The android is standing there looking at you. It wants to kill you."
- Too purple: "The stygian void of the colossal orbital platform wept tears of oxidised blood as the synthetic abomination prepared to unleash its cosmic wrath upon your fragile mortal forms."
- In voice: "The sector 4 airlock cycles with a grinding thud. Backup lighting flickers across the bulkheads, catching the reflective sheen on the infiltrator unit's faceplate. It raises a rivet gun, wordless."
- Too flat: "You find a datapad. It says the corporation knew about the alien virus but didn't tell the workers because it would cost too much money to fix."
- In voice: "A cracked datapad logs the quarterly risk assessment. The biological contaminant was noted six months ago. Operations deemed the mortality rate an acceptable loss compared to the cost of a quarantine shutdown."

### Structural & Procedural Defaults

- Default Campaign Subfolder: `campaigns/gradient-descent/`
- Campaign Hub Pages: `[index](../../directory/Fomalhaut/index.md)`, `[index](../../directory/Fomalhaut/Cloudbank/index.md)`, `[index](../../directory/Fomalhaut/Mergulhadores/index.md)`
- Chapter Naming Convention: `001.md`, `002.md`
- Chapter Timestamp Format: `YYYY-MM-DD HH:MM` (or `YYYY-MM-DD`)
- Location Front Matter Key: `location`
- Session Audio Language: `pt`
- Chapter Output Format: `Bilingual (Portuguese / British English)`
- Character Archetypes / Vocations: Marine, Roughneck, Commercial Spacer, Android, Marshal, Technician, Corporate Surveyor. Affiliations: ICC, Tanaka Heavy Industries, Makita Orbital, Hyperion Mining, Haruna Biotech.
- Session Prep Mode: Station Crawl / Derelict Megastructure / Corporate Extraction
- Active Party Roster: Olmo, Ezekiel, Drift (`directory/Fomalhaut/Mergulhadores/`)

## Gradient Descent campaign

- **Active Campaign Focus:** Gradient Descent is the primary active campaign. Sessions are played and recorded in Portuguese. Chapters are drafted bilingually: Portuguese prose first, followed by a `---` horizontal rule and an equivalent British English translation.
- **Abandoned industrial megastructure:** a vast android factory, dark, broken, zero-G, and too large for humans.
- **AI identity horror:** Monarch, brainscans, infiltrator androids, fake memories, and doubt over whether anyone is still human.
- **Step 3 Session Prep Substitution (The Bends):** For Gradient Descent, Step 3 of session preparation (Regional Hazards & Misfortune Table) is replaced by the **BND (The Bends)** mechanic (*Gradient Descent*, p. 9). Roll a Bends Check (`d100` vs PC's Bends score) for each PC at the start of prep or appropriate transitions, logging any identity disintegration or psychological consequences directly into the briefing rather than generating an environmental hazard table.
- **Corporate extraction nightmare:** artefact hunters, blockades, kill-teams, scavengers, and everyone trying to profit from a haunted machine.

## Markdown And Obsidian Conventions

- Preserve YAML front matter.
- Use existing front matter patterns such as `layout`, `title`, `parent`, `nav_order`, `type`, `image`, and `images`.
- Use relative markdown links for internal links, usually including the `.md` filename when linking source notes.
- Preserve Dataview queries, especially when they are inside Jekyll comments.
- Preserve Liquid includes such as `{% include header_directories.md %}` and gallery includes.
- Do not convert working Obsidian/Jekyll patterns into another linking style without being asked.
- Keep filenames and folder naming consistent with nearby files.

## Jekyll Commands

Run from the repo root.

Install dependencies:

```sh
bundle install
```

Build the site:

```sh
bundle exec jekyll build
```

Serve locally (this automatically extracts data using the native Jekyll Generator plugin loaded from `oude-mechanismen`):

```sh
bundle exec jekyll serve --trace
```

## Generated Data

There are no generated data files saved to `_data/`. The data for links, galleries, and last-modified dates is extracted automatically into Jekyll's memory by the `oude-mechanismen` data extractor plugin during build.

## Development Notes

- Respect the pinned versions in `Gemfile` and `Gemfile.lock`.
- If adding a Jekyll plugin, update both `Gemfile` and `_config.yml`.
- Keep GitHub Pages compatibility in mind.
- Do not make broad theme or layout changes unless the user asks.
- When changing includes or Sass, check the site with `bundle exec jekyll build`.

## Agent Behaviour

- Be conservative with campaign continuity.
- Prefer small, focused edits.
- Preserve the dual use of the repo: it must remain pleasant in Obsidian and buildable as a website.
- If a request touches prose and mechanics, maintain both flavour and table usability.
- **Branch Lifecycle:** Feature branches must be deleted immediately after their corresponding Pull Request is merged or closed. Never retain merged remote or local feature branches.
