# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/zbb.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/zbb.c`
- Purpose: Positive lowering tests for standard Zbb bit-manipulation intrinsics on RV32 and RV64.
- Important symbols: `orc_b_*`, `clz_*`, `ctz_*`, `cpop_*`; 64-bit-only functions are guarded with `#if __riscv_xlen == 64`.
- Dependencies/config: Uses `<riscv_bitmanip.h>` wrappers, `+zbb`, and `mem2reg`; checks map wrappers to LLVM intrinsics like `llvm.riscv.orc.b`, `llvm.ctlz`, `llvm.cttz`, `llvm.ctpop`.
- Integration role: Validates the public header API, not just raw builtins, and ensures cross-XLEN conditional exposure is consistent.
- Risks/study notes: The test assumes wrapper names and lowering targets stay stable. It is also a good map of which operations reuse generic LLVM intrinsics versus RISC-V-specific ones.
