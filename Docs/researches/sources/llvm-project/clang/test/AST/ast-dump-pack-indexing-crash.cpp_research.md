# Research: sources/llvm-project/clang/test/AST/ast-dump-pack-indexing-crash.cpp

Source group: `group-005026-d5b56ff3b986`
Grouped report: `Docs/researches/groups/group-005026-d5b56ff3b986_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-pack-indexing-crash.cpp`
Purpose: negative test for C++2c pack indexing recovery; invalid pack-indexing syntax must diagnose cleanly and not crash AST dumping.

Important symbols/config:
- Namespace `InvalidPacksShouldNotCrash`.
- Template `not_pack<T, V, Tp>()` and invalid uses `i...[0]`, `V...[0]`, `NotAPack...[0] a`, `T...[0] b`, `Tp...[0] c`.
- `RUN` uses `not %clang_cc1 -std=c++2c -ast-dump`.

Dependencies/integration role:
- Depends on parser/sema support for pack indexing and robust error recovery.
- Protects the AST dumper on malformed-but-parseable constructs in an evolving language feature area.

Risks/study notes:
- Error-recovery ASTs are inherently unstable; this test only asserts a few durable nodes.
- The checked `VarDecl` spellings show Clang still builds placeholder declarative structure for some invalid indexed types.
