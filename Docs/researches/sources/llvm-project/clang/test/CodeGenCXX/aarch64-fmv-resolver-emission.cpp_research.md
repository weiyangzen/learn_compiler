# Research: sources/llvm-project/clang/test/CodeGenCXX/aarch64-fmv-resolver-emission.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-fmv-resolver-emission.cpp`
Purpose: verifies emission policy for function multiversioning resolvers (`ifunc`) on AArch64 C++. The key distinction is whether a `target_version("default")` definition exists, only a declaration exists, or neither exists, and whether the symbol is used; those combinations decide between `ifunc`, plain declaration, or nothing. Integration role is FMV symbol management and resolver synthesis; risk is wrong dispatcher visibility or missed declaration materialization causing unresolved calls.
