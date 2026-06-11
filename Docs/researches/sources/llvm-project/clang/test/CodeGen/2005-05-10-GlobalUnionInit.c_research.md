# Research: sources/llvm-project/clang/test/CodeGen/2005-05-10-GlobalUnionInit.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2005-05-10-GlobalUnionInit.c`
Purpose: regression for nested union global initialized with a pointer literal. Key symbol is `union A E = { { (double*)12312 } };`; risk is nested-union constant emission.
