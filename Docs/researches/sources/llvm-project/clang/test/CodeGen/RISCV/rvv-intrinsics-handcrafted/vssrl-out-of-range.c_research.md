# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vssrl-out-of-range.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vssrl-out-of-range.c`
- Purpose: Negative test for `__riscv_vssrl_*` immediate range checking on `u32m1`.
- Symbols/config: Same `-verify` setup and same variant matrix as the previous file; every case uses invalid immediate `5` against expected range `[0, 3]`.
- Integration/risk/study: As shown, this is effectively identical to `vssra-out-of-range.c`’s body. The duplication may be intentional test redundancy, but it is more likely a copy/paste burden point.
