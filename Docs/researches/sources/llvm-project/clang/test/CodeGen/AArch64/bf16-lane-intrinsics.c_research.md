# Research: sources/llvm-project/clang/test/CodeGen/AArch64/bf16-lane-intrinsics.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/bf16-lane-intrinsics.c`
Purpose: verifies BF16 lane-copy intrinsics on little- and big-endian AArch64 emit correct extract/insert and byte-order shuffles. Important functions are `test_vcopy*_bf16_*`; integration is endianness-sensitive vector lane semantics.
