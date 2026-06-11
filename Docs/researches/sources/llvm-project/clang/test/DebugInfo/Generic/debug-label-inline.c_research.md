# Research: sources/llvm-project/clang/test/DebugInfo/Generic/debug-label-inline.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/debug-label-inline.c`
Purpose: verifies `DILabel` and `dbg.label` survive inlining with correct `inlinedAt` location. Important symbols are inline `f1`, label `top`, caller `f2`, and retainedNodes containing the label metadata. Integration is label debug-info emission plus inline location rewriting; risk is inliner/location handling regressions.
