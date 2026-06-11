# Research: sources/llvm-project/clang/test/Sema/attr-loader-uninitialized.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-loader-uninitialized.c`
Purpose: C-mode validation for `loader_uninitialized` on globals. Important cases include accepted plain/static/hidden globals, rejection of `extern` declarations and initializers, wrong arity, late redeclaration rules, `__private_extern__`, and incomplete types. Integration role: protects object-layout/linker-facing semantics of zero-initialization suppression. Study note: `const` is still allowed in C here, unlike the stronger C++ constructor/triviality checks.
