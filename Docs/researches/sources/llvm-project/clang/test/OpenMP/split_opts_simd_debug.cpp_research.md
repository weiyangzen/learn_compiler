# Research: sources/llvm-project/clang/test/OpenMP/split_opts_simd_debug.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_opts_simd_debug.cpp`
Smoke test that split survives optimized IR generation, `-fopenmp-simd` parsing, and debug-info emission. `test(int n)` should still show `.split.iv` at `-O1` and at `-O0 -g`, while `simd_ok` ensures syntax acceptance under `-fopenmp-simd`. Dependencies are optimizer interaction, debug metadata emission, and the simd-only front-end path. Risk is transformation being optimized away incorrectly or debug locations disappearing on generated split loops.
