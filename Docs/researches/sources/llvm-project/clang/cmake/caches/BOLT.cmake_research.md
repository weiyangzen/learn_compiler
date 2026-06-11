# Research: sources/llvm-project/clang/cmake/caches/BOLT.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/caches/BOLT.cmake`
Core BOLT toolchain preset: release build, `CLANG_BOLT=INSTRUMENT`, linker flags emitting relocs, projects `bolt;clang`, native target only, and toolchain-only distribution components. It prepares binaries suitable for post-link BOLT instrumentation/optimization. ABI/tooling relevance is high because linker flags alter emitted binary metadata.
