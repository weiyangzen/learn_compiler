# Research: sources/llvm-project/clang/test/Modules/Inputs/GNUAsm/NeedsGNUInlineAsm.framework/Headers/asm.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/GNUAsm/NeedsGNUInlineAsm.framework/Headers/asm.h`
Contains `__asm("foo");`; fixture to require GNU inline asm parsing. Risk/study: inclusion in wrong language mode should surface desired diagnostics.
