# Research: sources/llvm-project/clang/test/Analysis/diagnostics/initializer.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/initializer.cpp`
Diagnostic-note test for skipped virtual-base initialization. When `C` constructs `B`, `B`’s attempt to initialize virtual base `A` is skipped, and the emitted note must explain that once while remaining prunable from unrelated bug paths.
