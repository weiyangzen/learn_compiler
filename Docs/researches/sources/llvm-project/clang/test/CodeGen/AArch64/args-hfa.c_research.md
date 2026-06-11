# Research: sources/llvm-project/clang/test/CodeGen/AArch64/args-hfa.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/args-hfa.c`
Purpose: checks AArch64/Darwin HFA argument lowering for structs containing float/double arrays with varying explicit alignment. Important symbols are `S0`-`S3`, functions `f0`-`f3` and callers; integration is PCS differences in `alignstack` and coercion forms.
