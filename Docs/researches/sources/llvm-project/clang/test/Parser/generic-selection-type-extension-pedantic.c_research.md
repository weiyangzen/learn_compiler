# Research: sources/llvm-project/clang/test/Parser/generic-selection-type-extension-pedantic.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/generic-selection-type-extension-pedantic.c`
- Purpose: pedantic-warning placement test for Clang’s extension allowing a type as `_Generic`’s controlling operand.
- Key details: first `_Generic(int, ...)` warns as C2y extension; second `_Generic(12, ...)` is the standard baseline.
- Integration/risk/study notes: focused on exact warning site rather than deep behavior.
