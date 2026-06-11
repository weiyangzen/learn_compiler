# Research: sources/llvm-project/clang/test/CodeGen/darwin-string-literals.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/darwin-string-literals.c`
Purpose: validates Darwin string literal lowering, especially `__builtin___CFStringMakeConstantString` and UTF-16 `__ustring` placement. Globals `g0`-`g3` depend on Apple triple selection; study note is section placement and encoding fidelity for CFString-backed constants.
