# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_64-xsave.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-xsave.c`
Purpose: 64-bit counterpart to the XSAVE test, including both legacy and `64` suffixed builtins/intrinsics. Important symbols/config: same macro-selected families as i386 test, plus `_xsave64/_xrstor64/_xsaveopt64/_xsavec64/_xsaves64/_xrstors64`. Dependencies/integration: `<x86intrin.h>`; checks 64-bit pointer alignment and mask splitting into high/low i32 pieces. Risks/study notes: broader than i386 because it distinguishes `xsave` vs `xsave64` intrinsic names.
