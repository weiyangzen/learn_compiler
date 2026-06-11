# Research: sources/llvm-project/clang/test/CodeGen/RISCV/bitint.c

Source group: `group-005178-7b7c45cb37b3`
Grouped report: `Docs/researches/groups/group-005178-7b7c45cb37b3_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/bitint.c`
- Purpose: tests RISC-V ABI/codegen for `_BitInt(N)` arithmetic and float conversion across widths below register size, just above it, and far above it.
- Important symbols/config: functions for `_BitInt(17)`, `(32)`, `(65)`, `(77)`, `(200)` in signed/unsigned/default forms; conversions `test_bitint_200_to_float` and `test_float_to_bitint_200`; `RUN` variants for RV64, RV32, and RV32 with `-fforce-enable-int128`.
- Dependencies/integration: exercises Clang ABI lowering into raw LLVM integer widths (`i17`, `i65`, `i200`) and widened storage containers (`i128`, `i256`) with `sret`/by-pointer passing when native register passing is not viable. TBAA metadata is checked on memory loads/stores for oversized values.
- Observed behavior: RV64 can directly pass/return up to 77-bit values in IR scalars; RV32 lowers 65/77-bit values through pointers to `i128` containers, truncating and re-extending around the real width. Width 200 always uses `i256` containers on both targets.
- Risks/study notes: signedness affects ABI attributes (`signext`/`zeroext`) for narrow register-passed cases and `sext`/`zext` back into container widths for aggregate-lowered cases. This file is a strong guide to how Clang separates semantic bit width from transport/storage width.
