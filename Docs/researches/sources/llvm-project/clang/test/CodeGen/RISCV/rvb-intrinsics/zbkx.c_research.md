# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/zbkx.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/zbkx.c`
- Purpose: Positive lowering tests for crossbar permutation instructions from Zbkx.
- Important symbols: RV32-only `xperm8_32`/`xperm4_32` and RV64-only `xperm8_64`/`xperm4_64`.
- Dependencies/config: `<riscv_bitmanip.h>`, `+zbkx`, `mem2reg`, with compile-time XLEN guards.
- Integration role: Confirms both element-granularity variants lower to width-specific `llvm.riscv.xperm{4,8}` intrinsics.
- Risks/study notes: This file is mostly about correct intrinsic symbol selection by width; semantics are delegated entirely to the backend intrinsic implementation.
