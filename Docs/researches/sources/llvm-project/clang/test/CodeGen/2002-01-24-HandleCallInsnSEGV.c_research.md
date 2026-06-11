# Research: sources/llvm-project/clang/test/CodeGen/2002-01-24-HandleCallInsnSEGV.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-01-24-HandleCallInsnSEGV.c`
Purpose: regression for a crash around emitting a call followed by `return`. Important symbol is `ap_os_dso_unload` calling `dlclose(handle)`; integration is compile-only LLVM emission; risk is around call/terminator lowering.
