# Research: sources/llvm-project/clang/cmake/caches/Fuchsia-stage2-instrumented.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/caches/Fuchsia-stage2-instrumented.cmake`
Instrumented stage2 preset for Fuchsia builds: includes `Fuchsia-stage2.cmake`, optionally enables bootstrap LLD on non-Apple hosts, expands `STAGE2_*` passthrough, sets training deps (`builtins`, `runtimes`), and disables `CLANG_PGO_TRAINING_USE_LLVM_BUILD`. It exists to generate PGO data for a Fuchsia-flavored bootstrap. Risk is high coupling to the surrounding Fuchsia PGO pipeline.
