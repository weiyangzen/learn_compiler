# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/riscv32-zkne.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/riscv32-zkne.c`
- Purpose: RV32 AES encryption builtin lowering checks for Zkne.
- Important symbols: `aes32esi` and `aes32esmi`, again with immediate `3`.
- Dependencies/config: `<riscv_crypto.h>`, `+zkne`, `mem2reg`.
- Integration role: Companion to the Zknd test, covering the encrypt-side intrinsics and their exact intrinsic names.
- Risks/study notes: Study alongside `riscv32-zknd.c`; the structure is nearly identical, so any divergence usually signals a broken builtin definition rather than test design.
