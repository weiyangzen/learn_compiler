# Research: sources/llvm-project/clang/test/AST/ast-dump-lookups.cpp

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-lookups.cpp`
- **Purpose:** Verifies the relationship between ordinary AST dumps, lookup-table dumps, combined dumps, and `#pragma clang __debug dump` behavior for a namespace and several expressions.
- **Important symbols/config:** Three `RUN` modes cover `-ast-dump`, `-ast-dump-lookups`, and both together; a fourth enables `PRAGMA` plus `-verify`. Key entities are `namespace Test`, `TypedefDecl T`, redeclared `VarDecl a`, ADL call `foo(Test::S{})`, member operator lookup, dependent-expression warnings, and specialization `S<wchar_t>::str`.
- **Dependencies/integration:** Depends on Clang debug pragma handling and `StoredDeclsMap` printing. The test integrates namespace lookup dumping with semantic expression dumping, including ADL and dependent contexts.
- **Risks/study notes:** The expected output distinguishes “primary DeclContext” vs full stored-map output, so minor dump formatting changes are brittle. Good file to study if you need how Clang exposes lookup state separately from declaration traversal.
