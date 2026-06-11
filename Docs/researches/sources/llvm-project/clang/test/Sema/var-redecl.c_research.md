# Research: sources/llvm-project/clang/test/Sema/var-redecl.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/var-redecl.c`
- Purpose: tests variable/function redeclaration conflicts across scopes, including shadowing and array bound redeclarations.
- Important symbols/configuration: `outer1..outer13`, `outer_test`, `outer_shadowing_test`, `g18/g19`, `a`, `b`, and local `extern` collisions.
- Dependencies/integration: `%clang_cc1 -verify`.
- Risks/study notes: good file for studying C’s separate namespaces plus scope-sensitive redeclaration lookup.
