# Research: sources/llvm-project/clang/test/CodeGen/mips-type-sizes.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-type-sizes.c`
Purpose: records scalar, complex, and pointer sizes across MIPS O32/N32/N64. Key symbols/config: many `sizeof` functions over integer, FP, complex, `_Bool`, `__WCHAR_TYPE__`, and `void *`; integration role is ABI data-model coverage; study note is the standout differences are `long`, pointers, and `long double`/`long double _Complex`.
