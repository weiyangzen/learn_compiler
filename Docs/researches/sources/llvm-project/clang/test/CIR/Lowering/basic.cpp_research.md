# Research: sources/llvm-project/clang/test/CIR/Lowering/basic.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/Lowering/basic.cpp`
Purpose: basic scalar-return lowering sanity test for CIR-to-LLVM. Important symbols: `f1`..`f4`; checks show allocas for retval and parameters, then load/store/ret sequences. Dependencies/integration: minimal lowering coverage for uninitialized locals, const locals, and by-value params. Risks/study notes: `f1` intentionally reads an uninitialized local; this is about structural lowering, not semantic correctness.
