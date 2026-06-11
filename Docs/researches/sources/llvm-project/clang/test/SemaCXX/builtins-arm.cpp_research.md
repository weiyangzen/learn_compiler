# Research: sources/llvm-project/clang/test/SemaCXX/builtins-arm.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/builtins-arm.cpp`
Purpose: ARM-specific `va_arg` constness regression. Important symbols: `test1(const __builtin_va_list &ap)`. Dependencies/config: `-triple armv7`. Integration role: ensures `__builtin_va_arg` requires a mutable `va_list` object under ARM AAPCS representation. Risks/study notes: ABI-specific to ARM’s struct-like `va_list`.
