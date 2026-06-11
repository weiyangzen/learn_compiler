# Research: sources/llvm-project/clang/test/SemaCXX/nested-name-spec.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/nested-name-spec.cpp`
- `Purpose / integration`: Very broad test for nested-name-specifier parsing and semantics across definitions, redeclarations, extra qualification, scope misuse, enum scopes, templates, typo recovery, and C++ version differences.
- `Key points`: Covers malformed `A::`, out-of-line definitions, illegal qualification inside functions, scoped enum nested-name use, global-scope qualification, incomplete types in NNS, typo `:` vs `::`, dependent-template NNS substitution, and many targeted regressions. This is one of the key parser/sema stress files for qualified-id handling.
