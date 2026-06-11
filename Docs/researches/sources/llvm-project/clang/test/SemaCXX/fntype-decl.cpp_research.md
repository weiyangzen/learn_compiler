# Research: sources/llvm-project/clang/test/SemaCXX/fntype-decl.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/fntype-decl.cpp`
Purpose: checks that function type aliases participate in redeclaration and redefinition rules exactly like spelled-out function declarations. Symbols/config: `typedef void fn(int);`, alias `g_type`, declarations/definitions for `f`, `g`, and `h`. Dependencies/integration: pure Sema test for “differ only in return type” and duplicate definition diagnostics. Risks/study: minimal file but useful for name lookup through typedef’d function types and note attachment on prior declarations.
