# Research: sources/llvm-project/clang/test/CodeGen/2003-12-14-ExternInlineSupport.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-12-14-ExternInlineSupport.c`
Purpose: checks `extern __inline__` in gnu89 does not emit an unused out-of-line definition. Key check is `CHECK-NOT: dead_function`; integration role is inline/linkage semantics.
