# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/riscv64-zknd.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/riscv64-zknd.c`
- Purpose: RV64 AES decrypt-side lowering coverage for Zknd.
- Important symbols: `aes64dsm`, `aes64ds`, `aes64im`.
- Dependencies/config: `<riscv_crypto.h>`, `+zknd`, `mem2reg`.
- Integration role: Confirms 64-bit decrypt and inverse-mixcolumn style builtins map to the correct target intrinsics.
- Risks/study notes: Very direct wrapper tests; useful mainly as a lookup table for naming conventions.
