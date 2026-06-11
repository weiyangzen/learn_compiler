# Research: sources/llvm-project/clang/test/Sema/dllimport.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/dllimport.c`
Main C test for `dllimport`, mirroring `dllexport` but with extra definition restrictions and target-family differences (`MS`, `GNU`, `WI`). Key symbols are `GlobalDecl*`, `GlobalRedecl*`, `redecl*`, `inlineFunc*`, and local-scope redeclarations; integration role is import attribute merging, definition rejection, and import-vs-definition rewriting behavior. Risk is high because diagnostics intentionally differ by toolchain family.
