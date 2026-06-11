# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/complex.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/complex.c`
Purpose: broad key-instruction test for `_Complex float` loads/stores and arithmetic, including libcall-backed division/multiplication paths and C-only real/complex compound ops. Important symbols are globals `ci/f` and function `test`. Integration is complex arithmetic lowering with source-atom grouping over paired real/imag operations and PHIs; risk is very high because control-flow and libcall lowering can shift.
