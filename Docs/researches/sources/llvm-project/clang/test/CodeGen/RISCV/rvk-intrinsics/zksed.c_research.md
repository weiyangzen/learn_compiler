# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/zksed.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/zksed.c`
- Purpose: Positive lowering tests for SM4-related crypto intrinsics in Zksed on both RV32 and RV64.
- Important symbols: `sm4ks` and `sm4ed`, each passing immediate `0`.
- Dependencies/config: `<riscv_crypto.h>`, `+zksed`, `mem2reg`.
- Integration role: Validates the common-width API surface for SM4 operations.
- Risks/study notes: As with AES immediate forms, the exact constant immediate is part of the checked IR contract.
