# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/riscv32-zknd.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/riscv32-zknd.c`
- Purpose: RV32 crypto lowering test for AES decryption-round builtins in Zknd.
- Important symbols: `aes32dsi` and `aes32dsmi`, both passing an immediate round-selector value `3`.
- Dependencies/config: `<riscv_crypto.h>`, `+zknd`, `mem2reg`.
- Integration role: Verifies the crypto header wrappers and immediate operand plumbing into `llvm.riscv.aes32*` intrinsics.
- Risks/study notes: Immediate-valued operands are part of the contract here; backend/frontend changes that stop treating them as immediates would be caught by this shape.
