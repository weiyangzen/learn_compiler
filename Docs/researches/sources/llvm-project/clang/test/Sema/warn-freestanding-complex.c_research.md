# Research: sources/llvm-project/clang/test/Sema/warn-freestanding-complex.c

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-freestanding-complex.c`
- Purpose: checks that `_Complex` use in freestanding C99 mode emits the expected pedantic extension warning.
- Important symbols/config: single function `foo(float _Complex c)` under `-ffreestanding -pedantic`.
- Dependencies/integration: minimal parser/Sema extension test, no library dependence.
- Risks/study notes: highly targeted wording test; any policy change around freestanding complex support would require updating the expected warning text.
