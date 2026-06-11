# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/zksh.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvk-intrinsics/zksh.c`
- Purpose: Positive lowering tests for SM3 helper intrinsics in Zksh.
- Important symbols: `sm3p0` and `sm3p1`.
- Dependencies/config: `<riscv_crypto.h>`, `+zksh`, `mem2reg`.
- Integration role: Minimal sanity coverage for the SM3 portion of the crypto header surface across RV32/RV64.
- Risks/study notes: Straight mapping tests; little ABI complexity, mostly frontend exposure and intrinsic naming.
