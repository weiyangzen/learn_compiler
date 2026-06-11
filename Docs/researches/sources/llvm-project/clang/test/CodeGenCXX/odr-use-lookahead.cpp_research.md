# Research: sources/llvm-project/clang/test/CodeGenCXX/odr-use-lookahead.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/odr-use-lookahead.cpp`
Purpose: tiny compile-only regression for parser/Sema lookahead cases that should not trigger bad odr-use handling during CodeGen setup. Important symbols: `PR43080::f` using `sizeof i<i` and `PR42861::s` used in `alignas(s)`. Dependencies/integration: no `FileCheck`; successful `-emit-llvm-only` is the assertion. Risks/study notes: primarily protects subtle front-end expression classification rather than interesting IR shape.
