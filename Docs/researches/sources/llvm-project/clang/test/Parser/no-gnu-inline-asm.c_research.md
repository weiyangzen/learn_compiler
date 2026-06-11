# Research: sources/llvm-project/clang/test/Parser/no-gnu-inline-asm.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/no-gnu-inline-asm.c`
- Purpose: verifies GNU inline asm is rejected under `-fno-gnu-inline-asm` while asm labels remain allowed.
- Key details: top-level `asm`, statement asm, and `asm volatile` all error; `__asm("__foo_func")` on a declaration and `asm("bar1")` label syntax are accepted. Empty/whitespace asm strings are also allowed.
- Integration/risk/study notes: distinguishes GNU asm statements from asm labels.
