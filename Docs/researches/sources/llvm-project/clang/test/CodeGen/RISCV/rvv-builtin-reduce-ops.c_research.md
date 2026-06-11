# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-builtin-reduce-ops.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-builtin-reduce-ops.c`
- Purpose: Verifies generic reduction builtins over RVV types lower to LLVM vector-reduction intrinsics.
- Important symbols: `__builtin_reduce_add/and/or/xor/max/min/maximum/minimum/mul` exercised over signed, unsigned, floating-point, different LMULs, and different element widths.
- Dependencies/config: Requires registered RISC-V target, `+v`, `<riscv_vector.h>`, and runs `opt -passes=sroa` before checking.
- Integration role: Tests frontend builtin type resolution independent of target-specific RVV instruction selection; the result should be canonical LLVM `llvm.vector.reduce.*` intrinsics on scalable vector types like `nxv2i32`.
- Risks/study notes: The main subtlety is that builtin names like `reduce_max` dispatch differently based on element signedness/type category. This file is a useful compact reference for that overload behavior.
