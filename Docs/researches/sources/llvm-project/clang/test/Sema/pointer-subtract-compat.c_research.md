# Research: sources/llvm-project/clang/test/Sema/pointer-subtract-compat.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/pointer-subtract-compat.c`
- Purpose: validates pointer subtraction between compatible pointer types and warns on function-pointer subtraction as a GNU extension.
- Key symbols: `a(char* a, rchar* b)`, `f0(void (*fp)(void))`.
- Integration/risk/study: small compatibility/extension boundary test.
