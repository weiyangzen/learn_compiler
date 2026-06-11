# Research: sources/llvm-project/clang/test/DebugInfo/Generic/split-debug-inlining.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/split-debug-inlining.c`
Purpose: verifies `-fsplit-dwarf-inlining` controls whether `splitDebugInlining` appears in the compile unit metadata. Important symbol is `f`. Integration is CU-level split-DWARF inlining policy; risk is attribute omission/default handling.
