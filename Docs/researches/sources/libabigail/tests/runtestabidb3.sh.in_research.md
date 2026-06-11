# Research: sources/libabigail/tests/runtestabidb3.sh.in

Source group: `group-004747-91b70f5493ff`
Grouped report: `Docs/researches/groups/group-004747-91b70f5493ff_research.md`

## `sources/libabigail/tests/runtestabidb3.sh.in`
- Purpose: negative test ensuring `abidb --submit` fails for a shared library built without debug info.
- Important symbols/config: builds `libtestnodebuginfo.so` from `test-no-debug-info.cc`, runs `abidb --submit`, and treats non-zero exit as expected success.
- Dependencies: `git`, `gcc`/`g++`, `eu-readelf`, `debuginfod-find`, `abidw`, `abidb`, `abicompat`.
- Integration role: covers failure handling when required ABI extraction metadata is missing.
- Risks: `g++` is used but only `gcc` is prereq-checked; cleanup again is not trap-protected; output inspection is via git dump, not structured assertions.
- Study notes: complements `runtestabidb2` by validating the tool’s refusal path instead of compatibility analysis.
