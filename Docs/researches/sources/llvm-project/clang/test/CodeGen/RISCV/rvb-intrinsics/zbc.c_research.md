# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/zbc.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/zbc.c`
- Purpose: Positive lowering coverage for carry-less multiply intrinsics from Zbc.
- Important symbols: `clmul_*`, `clmulh_*`, `clmulr_*`, with availability split by XLEN.
- Dependencies/config: `<riscv_bitmanip.h>`, `+zbc`, `mem2reg`; lowers to `llvm.clmul` and RISC-V-specific high/reversed variants.
- Integration role: Confirms header wrappers choose the right intrinsic names and target-width specializations.
- Risks/study notes: `clmul` uses a generic LLVM intrinsic while `clmulh/clmulr` are target-specific here; that asymmetry is worth remembering when tracing backend support.
