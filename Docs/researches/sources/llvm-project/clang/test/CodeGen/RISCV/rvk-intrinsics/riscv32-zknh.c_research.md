# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/riscv32-zknh.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/riscv32-zknh.c`
- Purpose: RV32 hashing/sha builtin lowering coverage for Zknh.
- Important symbols: SHA-256 single-operand forms and RV32 split-lane SHA-512 helper forms like `sha512sig0h/l`, `sha512sum0r`, `sha512sum1r`.
- Dependencies/config: `<riscv_crypto.h>`, `+zknh`, `mem2reg`.
- Integration role: Ensures the frontend exposes the RV32-specific SHA-512 decomposition helpers and lowers each to the correct `llvm.riscv.*` intrinsic.
- Risks/study notes: The high/low/right-half naming is easy to mix up; this file is a compact reference for the exact builtin-to-intrinsic mapping.
