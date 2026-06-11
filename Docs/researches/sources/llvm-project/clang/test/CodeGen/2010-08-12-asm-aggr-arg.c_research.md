# Research: sources/llvm-project/clang/test/CodeGen/2010-08-12-asm-aggr-arg.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2010-08-12-asm-aggr-arg.c`
Purpose: ensures matching inline-asm input/output constraints work with small aggregate values coerced as integers. Key symbols are `struct wrapper` and `__asm__("xyz" : "=r" (w) : "0" (w));`.
