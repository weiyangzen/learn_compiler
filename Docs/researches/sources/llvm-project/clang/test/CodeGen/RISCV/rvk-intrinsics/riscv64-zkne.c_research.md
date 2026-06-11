# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/riscv64-zkne.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/riscv64-zkne.c`
- Purpose: RV64 AES encrypt-side lowering coverage for Zkne.
- Important symbols: `aes64es` and `aes64esm`.
- Dependencies/config: `<riscv_crypto.h>`, `+zkne`, `mem2reg`.
- Integration role: Completes the encrypt/decrypt split across RV64 crypto extensions.
- Risks/study notes: Small file, but it protects exact intrinsic spelling and parameter width.
