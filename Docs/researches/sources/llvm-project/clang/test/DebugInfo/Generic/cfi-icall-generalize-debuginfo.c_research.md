# Research: sources/llvm-project/clang/test/DebugInfo/Generic/cfi-icall-generalize-debuginfo.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/cfi-icall-generalize-debuginfo.c`
Purpose: tests that CFI icall pointer-generalization changes the type-test metadata string while leaving ordinary debug types intact. Important symbols are `f`, `g`, the generalized metadata strings like `"_ZTSFPvPKvS_E.generalized"`, and retained `DILocalVariable` types for `const char*` / `const char**`. Integration is CFI signature mangling plus debug annotation; risk is string-format brittleness and dependence on generalization policy.
