# Research: sources/libabigail/tests/test-read-dwarf.cc

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tests/test-read-dwarf.cc`
- Purpose: DWARF reader regression suite covering a very broad matrix of ELF, compressed inputs, suppressions, aliases, private-type dropping, bug regressions, fallback, and macro-guarded platform cases.
- Important symbols/config: `in_out_specs[]` is the coverage map. `test_task_dwarf::perform()` differs from BTF/CTF tests: it does not use the reader API directly, but shells out to `tools/abidw` with `--no-parameter-names --no-architecture --no-load-undefined-interfaces --type-id-style ... --no-corpus-path`, optional `--suppr`, optional header filtering, and optional extra reader options, then calls `run_abidw()` and `run_diff()`.
- Dependencies/integration/risks/study notes: this is more of an end-to-end CLI consistency suite than a unit test of `abg-dwarf-reader`. Visible risk: cases with `NULL` `in_abi_path`/`out_abi_path` return early via `set_out_abi_path()` before any command is run, so the “bogus binary” entries shown here do not obviously exercise failure handling inside this function.
