# Research: sources/llvm-project/clang/test/Parser/MicrosoftExtensionsInlineAsm.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/MicrosoftExtensionsInlineAsm.c`
Purpose: confirms MS-style inline assembly blocks parse in C mode on x86 targets. The body uses `__asm { ... }` inside a `__forceinline` function implementing `InterlockedBitTestAndSet`. Integration role is parser acceptance of Intel/MS asm block syntax.
