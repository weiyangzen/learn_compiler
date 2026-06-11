# Research: sources/libabigail/tests/test-ini.cc

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tests/test-ini.cc`
- Purpose: regression harness for `abinilint`; it runs the tool on `.abignore`/INI-like inputs and diffs stdout against checked-in expected outputs.
- Important symbols/config: `InOutSpec` stores input file, expected output, destination output, and extra CLI options. `main()` resolves source/build roots using helpers from `test-utils`, ensures output directories exist, runs `tools/abinilint`, treats tool exit bits via `abidiff_status_has_error`, then `diff -u`s results and updates pass/fail counters with `emit_test_status_and_update_counters`.
- Dependencies/integration/risks/study notes: integration is pure CLI-level. Risks are the same shell-string/redirect fragility seen elsewhere and the reuse of `abidiff_status` semantics for a different tool interface.
