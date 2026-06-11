# Research: sources/llvm-project/clang/test/CodeGen/builtins-arm-exclusive.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-arm-exclusive.c`
Extensive ARM/AArch64 lowering coverage for exclusive load/store builtins (`ldrex/ldaex/strex/stlex/clrex` plus 64-bit and AArch64 128-bit forms). It verifies type-directed lowering to the right LLVM intrinsics, integer/float/pointer bitcasts, and lo/hi packing for multiword results; risk is ABI-width confusion between ARM32, AArch64, pointers, doubles, and `__int128`.
