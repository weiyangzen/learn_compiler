# Research: sources/llvm-project/clang/test/CodeGen/dllexport.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/dllexport.c`
Purpose: comprehensive dllexport behavior test for globals and functions, redeclarations, inline functions, and precedence against `dllimport`. Important symbols are the `Global*`, `Precedence*`, `def`, `inlineFunc`, `redecl*`, `precedence*` families; study note is this is key Windows ABI coverage where redeclaration merging rules matter.
