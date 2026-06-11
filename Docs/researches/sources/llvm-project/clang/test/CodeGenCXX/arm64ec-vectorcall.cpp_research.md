# Research: sources/llvm-project/clang/test/CodeGenCXX/arm64ec-vectorcall.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/arm64ec-vectorcall.cpp`
- Purpose: Diagnostic test for unsupported `__vectorcall` codegen on ARM64EC while still permitting distinct function types for declarations.
- Key points: declarations and overloads using `__vectorcall` types are accepted, but defining or calling actual `__vectorcall` functions (`f4`, `f5`) is expected to error. Study note: this protects STL/header compatibility without pretending the ABI is implemented.
