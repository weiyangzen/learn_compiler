# Research: sources/llvm-project/clang/test/CodeGen/2003-11-01-C99-CompoundLiteral.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-11-01-C99-CompoundLiteral.c`
Purpose: regression for designated initialization with compound literals in C99. Key code is `work = { lock: (spinlock_t) { 0 }, };`; integration is initializer lowering for named fields.
