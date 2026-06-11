# Research: sources/llvm-project/clang/test/Sema/attr-nonblocking-constraints.cpp

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-nonblocking-constraints.cpp`
Purpose: comprehensive C++ effects-analysis test for `[[clang::nonblocking]]`. It exercises allocation, exceptions, statics, virtual dispatch, template expansion, lambdas/blocks, function pointers, constructors/destructors, default arguments, member initializers, builtins, requires/noexcept skipping, and the warning that nonblocking implies `noexcept`; integration role is the core FXAnalysis surface, and the biggest risk area is missed implicit calls or over-traversal into unevaluated/template-only contexts.
