# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/riscv64-xtheadbb.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvb-intrinsics/riscv64-xtheadbb.c`
- Purpose: RV64 counterpart to the XTheadBb builtin lowering checks.
- Important symbols: Adds `clz_64`/`clo_64` alongside 32-bit forms; 64-bit builtin returns are truncated to `i32`, matching the C API’s `unsigned int` result type.
- Dependencies/config: `+xtheadbb`, `mem2reg`, `FileCheck` on optimized LLVM IR.
- Integration role: Ensures both 32-bit and 64-bit builtin entry points are wired correctly on RV64 targets.
- Risks/study notes: The interesting detail is the explicit `trunc i64 -> i32`; this test would catch accidental signature drift in the builtin definition.
