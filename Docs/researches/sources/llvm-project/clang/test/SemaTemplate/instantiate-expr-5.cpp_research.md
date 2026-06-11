# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-expr-5.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-expr-5.cpp`
Purpose: smaller regression set for postfix increment in templates, `__builtin_offsetof` with nested members and anonymous unions, and invalid unary `+` on class members. Key symbols are `x(A)`, `PR5880::A`, `AnonymousUnion`, and `AddrOfClassMember::S`; integration is expression building for builtin-offsetof and member-address contexts.
