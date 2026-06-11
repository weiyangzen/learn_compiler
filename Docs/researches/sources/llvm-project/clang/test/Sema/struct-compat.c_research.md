# Research: sources/llvm-project/clang/test/Sema/struct-compat.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/struct-compat.c`
- Purpose: tests C struct compatibility rules across scopes and anonymous struct redeclarations.
- Important symbols/configuration: repeated `extern struct {int a;} x` should fail; inner `struct x {int a;}` inside `a()` is incompatible with outer forward declaration; local `struct x {char x;}` in `b()` is incompatible with global `struct x {int a;}`.
- Dependencies/integration: `%clang_cc1 -pedantic -verify`; exercises redeclaration logic and C99 scope-based tag compatibility.
- Risks/study notes: relies on distinct-scope tag semantics that are easy to mis-handle in AST/type comparison code.
