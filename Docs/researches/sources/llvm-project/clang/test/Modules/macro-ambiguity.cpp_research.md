# Research: sources/llvm-project/clang/test/Modules/macro-ambiguity.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/macro-ambiguity.cpp`
Purpose/role: stress test for ambiguous macro expansion across multiple prebuilt modules and textual headers. Important symbols/configuration: builds modules `a`..`d` with different `-iquote` / `-isystem` search roots, then compiles with all plus textual `e`; checks warnings for `FOO*`, `BAR*`, `BAZ*` macros and note locations. Dependencies/integration: `%S/Inputs/macro-ambiguity/module.modulemap` plus per-module quote/system header trees. Risks/study notes: key nuance is system-vs-non-system provenance affects whether ambiguity is warned.
