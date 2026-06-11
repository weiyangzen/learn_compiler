# Research: sources/llvm-project/clang/lib/Tooling/Inclusions/Stdlib/CMakeLists.txt

Source group: `group-005007-e7a133de192e`
Grouped report: `Docs/researches/groups/group-005007-e7a133de192e_research.md`

## `sources/llvm-project/clang/lib/Tooling/Inclusions/Stdlib/CMakeLists.txt`
Build config for the stdlib include-mapping library. It contains a targeted MSVC ARM64 workaround that rewrites compile options for `StandardLibrary.cpp` under specific compiler/version/arch conditions, then builds `clangToolingInclusionsStdlib` from `StandardLibrary.cpp` linked against `clangAST`. Integration role is packaging the standard-library symbol/header recognizer separately from generic include tooling. Study note: the per-source compile-options hack suggests `StandardLibrary.cpp` is expensive enough on affected toolchains to need local mitigation.
