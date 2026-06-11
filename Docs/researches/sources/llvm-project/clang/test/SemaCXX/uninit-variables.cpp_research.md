# Research: sources/llvm-project/clang/test/SemaCXX/uninit-variables.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/uninit-variables.cpp`
- Purpose: general `-Wuninitialized` tests focused on ordinary uses rather than self-initialization.
- Important symbols/config: reference invalidation by calls, unevaluated contexts, polymorphic `typeid`, no-op / bit casts, const-reference passing, and a lambda regression (`PR19996`).
- Dependencies/integration: checks interaction between Sema’s uninitialized analysis and lvalue references, function calls, RTTI, unreachable code, and exception constructs.
- Risks/study notes: important distinction between “use” and “may be written through reference/call”. The polymorphic `typeid(*a)` case is a classic evaluated-operand edge.
