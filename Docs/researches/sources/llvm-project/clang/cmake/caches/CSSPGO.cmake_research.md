# Research: sources/llvm-project/clang/cmake/caches/CSSPGO.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/caches/CSSPGO.cmake`
Single-purpose wrapper setting `BOOTSTRAP_LLVM_BUILD_INSTRUMENTED` to `"CSSPGO"` and including `PGO.cmake`. It selects context-sensitive sampling PGO mode for the standard PGO pipeline. No independent risks beyond the included flow.
