# Research: sources/llvm-project/clang/test/CodeGen/bitfield-access-pad.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bitfield-access-pad.c`
Purpose: regression matrix for zero-length bitfield padding and record layout lowering across many ABIs, endiannesses, and unaligned-access policies. Important symbols are `P1`..`P11`, `-fno-bitfield-type-align`, and the `LAYOUT-*`/`CHECK` prefixes validating both emitted LLVM struct types and `CGBitFieldInfo` storage offsets. Integration role: pins Clang CodeGen’s ABI-sensitive bitfield packing rules, especially how zero-width fields of differing base types force or suppress padding. Risk/study note: this file is dense because a single semantic change can be target-correct on one triple and wrong on another; Darwin 32-bit, M68K, strict-align, and ARM64 no-type-align cases are the notable divergence points.
