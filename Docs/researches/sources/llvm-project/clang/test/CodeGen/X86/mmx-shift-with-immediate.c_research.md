# Research: sources/llvm-project/clang/test/CodeGen/X86/mmx-shift-with-immediate.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/mmx-shift-with-immediate.c`
Purpose: ensures MMX shift intrinsics accept non-constant `int c` arguments and still lower to the immediate-form LLVM intrinsics. Important symbols are `_mm_{slli,srli,srai}_{pi16,pi32,si64}`. Integration role: checks Clang wrapper semantics where the C API takes `int` but IR still uses the intrinsic’s immediate parameter slot. Risk/study note: this is about frontend lowering shape, not constant-range enforcement.
