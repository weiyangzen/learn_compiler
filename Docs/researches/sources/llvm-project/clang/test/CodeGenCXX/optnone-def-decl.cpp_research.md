# Research: sources/llvm-project/clang/test/CodeGenCXX/optnone-def-decl.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/optnone-def-decl.cpp`
Purpose: tests attribute merging between declarations and definitions for free functions. Important symbols: `decl_only`, `def_only`, `def_and_decl`, `always_inline_function`, `optnone_function`, `forceinline_optnone_function`, and their callers. Dependencies/integration: verifies final IR attribute sets under Itanium/MS-extension mode. Risks/study notes: specifically guards against emitting illegal `alwaysinline`+`noinline` combinations and against inlining optnone callees into users.
