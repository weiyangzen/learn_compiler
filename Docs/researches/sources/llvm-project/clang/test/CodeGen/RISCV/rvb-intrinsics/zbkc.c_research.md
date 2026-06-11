# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/zbkc.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/zbkc.c`
- Purpose: Positive lowering tests for the smaller Zbkc subset.
- Important symbols: `clmul_*` and `clmulh_*`; unlike `zbc.c`, `clmulr` is absent.
- Dependencies/config: `<riscv_bitmanip.h>`, `+zbkc`, `mem2reg`.
- Integration role: Distinguishes subset behavior from full Zbc coverage and verifies the same wrapper APIs lower correctly when only the crypto-oriented subset is enabled.
- Risks/study notes: Easy file to compare against `zbc.c` to see which operations belong to which extension subset.
