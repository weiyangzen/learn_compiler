# Research: sources/llvm-project/clang/test/CodeGen/aapcs64-align.cpp

Source group: `group-005737-6d5b8d639701`
Grouped report: `Docs/researches/groups/group-005737-6d5b8d639701_research.md`

## `sources/llvm-project/clang/test/CodeGen/aapcs64-align.cpp`
- Purpose: checks AArch64 AAPCS64 layout/alignment and calling convention for large bitfields and `_BitInt(N)` members.
- Important symbols/config: `BITINT129/127/63/32/9/8` with `__builtin_offsetof`, plus `OverSizedBitfield`, `VeryOverSizedBitfield`, `RidiculouslyOverSizedBitfield`; built with `-triple aarch64-none-elf -O2 -fexperimental-max-bitint-width=1024`.
- Dependencies/integration: uses `extern "C"` to stabilize ABI expectations and FileCheck against returned offsets, emitted globals for `sizeof`/`alignof`, and argument passing in `g7/g8/g9`.
- Visible ABI rules under test:
  - `_BitInt(129)` and `_BitInt(127)` align to 16-byte offsets after a leading `char`.
  - Smaller `_BitInt` widths align down to 8/4/2/1 bytes as expected.
  - Bitfield width 64 uses an `i64` container and direct passing.
  - Width 128 uses an `i128` container/alignment and still passes directly.
  - Width 256 still aligns to 16 but expands to 32-byte size and crosses the PCS “pass directly” limit, so it is passed indirectly by pointer.
- Risks: exact ABI assumptions are target-specific; this test will move if AArch64 `_BitInt` or oversized-bitfield ABI policy changes.
- Study notes: this file is especially useful for separating “container type chosen for the bitfield” from “overall aggregate size/alignment” and from “PCS passing mode”.
