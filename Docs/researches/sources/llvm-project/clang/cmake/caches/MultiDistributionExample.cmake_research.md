# Research: sources/llvm-project/clang/cmake/caches/MultiDistributionExample.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/caches/MultiDistributionExample.cmake`
Example of multiple LLVM distributions from one build: optimized AArch64/ARM/X86 build, projects/runtimes enabled, distributions `Toolchain` and `Development`, and explicit component lists for runtime headers, user tools, and exported CMake targets. It serves as packaging guidance more than product config. Study note: the comments explain why both project exports and distribution exports must be installed.
