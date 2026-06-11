# Research: sources/llvm-project/clang/cmake/caches/BOLT-PGO.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/caches/BOLT-PGO.cmake`
Combines BOLT and PGO bootstrapping: enables `bolt;clang;lld`, defines stage2/stage3-like bootstrap targets for `clang-bolt` and distribution install, points `PGO_BUILD_CONFIGURATION` at `BOLT.cmake`, then includes either `PGO.cmake` or `CSSPGO.cmake` indirectly. It is an orchestration cache tying profile generation to BOLT-instrumented toolchains. Risk is compositional complexity: actual behavior depends on multiple included caches and `BOLT_PGO_CMAKE_CACHE`.
