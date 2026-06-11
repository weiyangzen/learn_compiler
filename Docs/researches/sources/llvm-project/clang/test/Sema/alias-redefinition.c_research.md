# Research: sources/llvm-project/clang/test/Sema/alias-redefinition.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/alias-redefinition.c`
Alias-attribute redefinition test on ELF targets. It verifies that alias declarations behave like definitions for redeclaration purposes, forbids combining alias with a function/variable definition, and rejects alias-after-definition or alias-after-tentative-definition cases. Integration is with symbol attribute handling in Sema before CodeGen.
