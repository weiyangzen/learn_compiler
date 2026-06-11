# Research: sources/llvm-project/clang/test/SemaCXX/attr-nonnull.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-nonnull.cpp`
Purpose: test `nonnull` parameter-index semantics across constructors, static/member functions, explicit object parameters, reference parameters, operator overloads, and constexpr evaluation. Integration role spans semantic checks and constant-interpreter parity; the main risk is parameter indexing around implicit/explicit `this`.
