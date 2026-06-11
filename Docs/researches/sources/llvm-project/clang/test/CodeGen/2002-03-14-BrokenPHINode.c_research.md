# Research: sources/llvm-project/clang/test/CodeGen/2002-03-14-BrokenPHINode.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-03-14-BrokenPHINode.c`
Purpose: regression for PHI arity/predecessor consistency. Key code is partially initialized locals across `if/else` with return `asa+(int)Val`; integration is compile-only; risk is malformed SSA construction in unreachable/empty branches.
