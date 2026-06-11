# Research: sources/libabigail/tests/runtestabidb2.sh.in

Source group: `group-004747-91b70f5493ff`
Grouped report: `Docs/researches/groups/group-004747-91b70f5493ff_research.md`

## `sources/libabigail/tests/runtestabidb2.sh.in`
- Purpose: regression test for `abidb`/`abicompat` using a locally built shared library and client, then intentionally breaking ABI compatibility.
- Important symbols/config: builds `libabidb2.so` from `abidb2so.c`, submits it to `abidb`, links `abidb2client`, checks compatibility, rebuilds the library from `abidb2soBAD.c`, and expects `abicompat --check` failure.
- Dependencies: `gcc`, `git`, `eu-readelf`, `debuginfod-find`, `abidw`, `abidb`, `abicompat`.
- Integration role: exercises submit/check/update workflow plus ABI break detection using a controlled synthetic library.
- Risks: no `set -e`, so correctness relies on manual `RESULT_CODE` handling; cleanup is manual rather than `trap`-based; success path is inverted and easy to misread.
- Study notes: useful as a minimal end-to-end example of `abidb` storing one ABI revision and rejecting a later incompatible one.
