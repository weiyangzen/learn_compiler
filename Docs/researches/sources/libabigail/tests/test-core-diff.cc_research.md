# Research: sources/libabigail/tests/test-core-diff.cc

Source group: `group-004747-91b70f5493ff`
Grouped report: `Docs/researches/groups/group-004747-91b70f5493ff_research.md`

## `sources/libabigail/tests/test-core-diff.cc`
- Purpose: unit-style test of the internal shortest-edit-script diff engine on plain strings.
- Important symbols/config: `SESInOutSpec` provides expected report path plus two input strings; uses `compute_ses` and `display_edit_script`.
- Dependencies: `abg-diff-utils.h`, `abg-tools-utils.h`, `test-utils.h`, external `diff`.
- Integration role: low-level algorithmic verification beneath ABI diff reporting.
- Risks: returns `problem` as `int`/`bool` with `unsigned result = 1` unused except early return; otherwise straightforward.
- Study notes: this is the most isolated test in the set and good for understanding libabigail’s generic diff utility independent of ABI concepts.
