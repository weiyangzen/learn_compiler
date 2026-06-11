# Research: sources/llvm-project/clang/cmake/caches/VectorEngine.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/caches/VectorEngine.cmake`
Cross-toolchain preset for NEC Vector Engine plus host X86: disables ZLIB/ZSTD, enables per-target runtime dirs, selects `clang;clang-tools-extra` and runtimes, defines builtin/runtime targets for host and VE, tunes compiler-rt/openmp support, and packages a toolchain-only distribution. ABI/tooling relevance is strong because target-specific runtime/test flags and OpenMP install paths are hard-coded. Study note: comments explain VE as an accelerator cross-target, which motivates dual-target support.
