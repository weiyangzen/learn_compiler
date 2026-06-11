# Research: sources/llvm-project/clang/test/Sema/tentative-decls.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/tentative-decls.c`
- Purpose: broad coverage for tentative definitions, incomplete types, linkage mismatches, redefinitions, and private extern diagnostics.
- Important symbols/configuration: `struct a/b` cases, `i1..i6`, `pExtern`, `redef`, `a0/b0`, and local `extern`/`static` conflicts.
- Dependencies/integration: `%clang_cc1 -Wprivate-extern -pedantic -verify`; exercises symbol table merging and incomplete-type completion rules.
- Risks/study notes: important for file-scope declaration merging; several cases differentiate “tentative but later completed” from hard errors.
