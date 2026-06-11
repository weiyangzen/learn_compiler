# Research: sources/llvm-project/clang/test/SemaCXX/typo-correction-blocks.c

Source group: `group-006079-b9aa16f958c5`
Grouped report: `Docs/researches/groups/group-006079-b9aa16f958c5_research.md`

## `sources/llvm-project/clang/test/SemaCXX/typo-correction-blocks.c`
Objective-C/Blocks-flavored typo-correction test using `-fblocks` on an Apple triple. In `f`, the undeclared identifier `fuzzy` appears as the first argument to `g`, and Clang is expected to suggest the nearby global `fuzzys`; the block body also passes a `void *` to `h(int *)`, exercising recovery in a nested block expression. Integration role is typo correction within block-containing expressions, where parser/Sema context can be noisy. Risk is ranking the right candidate without destabilizing later diagnostics inside the block.
