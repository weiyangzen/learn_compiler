# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/riscv32-xtheadbb.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/riscv32-xtheadbb.c`
- Purpose: Verifies RV32 XTheadBb builtin lowering for count-leading-zero / count-leading-one style operations.
- Important symbols: `clz_32` lowers `__builtin_riscv_clz_32` to `llvm.ctlz.i32`; `clo_32` is implemented by bitwise-not plus the same ctlz intrinsic.
- Dependencies/config: Requires `-target-feature +xtheadbb`, emits LLVM IR after `mem2reg`, and checks optimized IR rather than frontend temporaries.
- Integration role: Confirms Clang builtin selection for a vendor extension maps to standard LLVM primitives when possible.
- Risks/study notes: `clo_32` has no dedicated intrinsic here; it relies on canonicalization through `~a` plus `ctlz`, so backend/legalization changes could affect shape if the optimization pipeline changes.
