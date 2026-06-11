# Research: sources/llvm-project/clang/test/CoverageMapping/system_macro_switch.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/system_macro_switch.cpp`
Purpose: crash/regression test for `case` labels produced by a user macro included from an `-isystem` header. Key symbols are `GENERIC`, `MID`, `types.def`, and the generated `foo`; integration is coverage mapping plus file-map hygiene across system-header macro expansions. Risk: file-index leakage is explicitly guarded by `CHECK-NOT` on extra `Expansion`/`File` entries.
