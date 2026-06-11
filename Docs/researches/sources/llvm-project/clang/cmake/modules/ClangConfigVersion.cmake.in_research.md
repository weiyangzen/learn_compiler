# Research: sources/llvm-project/clang/cmake/modules/ClangConfigVersion.cmake.in

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/modules/ClangConfigVersion.cmake.in`
Simple package-version policy template: major/minor must match exactly, and installed patch must be at least the requested patch to be compatible; exact patch sets `PACKAGE_VERSION_EXACT`. This is ABI-facing because it defines what external CMake consumers may treat as compatible. Study note: the compatibility rule is stricter than semver-style major-only matching.
