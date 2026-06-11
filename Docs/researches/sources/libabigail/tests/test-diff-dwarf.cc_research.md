# Research: sources/libabigail/tests/test-diff-dwarf.cc

Source group: `group-004747-91b70f5493ff`
Grouped report: `Docs/researches/groups/group-004747-91b70f5493ff_research.md`

## `sources/libabigail/tests/test-diff-dwarf.cc`
- Purpose: direct-library ABI diff regression suite for ELF files with DWARF debug info.
- Important symbols/config: large `in_out_specs` table of ELF pairs and goldens; `dwarf::read_corpus_from_elf` loads corpora, `compute_diff` creates `corpus_diff`, and only `d->has_changes()` emits a report.
- Dependencies: `abg-dwarf-reader.h`, `abg-comparison.h`, `abg-tools-utils.h`, `test-utils.h`; optional Rust case under `HAVE_DW_LANG_Rust_enumerator`.
- Integration role: validates core DWARF reader plus diff engine without going through the CLI.
- Risks: duplicate entry for `test3`; both reads share a single `status` variable and do not inspect it directly; no per-test counter/summary, only aggregate boolean.
- Study notes: setting corpus paths back to relative fixture names affects report stability and is easy to miss.
