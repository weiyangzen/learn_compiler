# Research: sources/llvm-project/clang/test/PCH/riscv-rvv-vectors.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/riscv-rvv-vectors.c`
Purpose: target-specific test that RISC-V vector builtin types and intrinsics can come from a PCH or C++20 header units. Split-file inputs include `<riscv_vector.h>` and a simple `__riscv_vadd_vv_u64m4` wrapper; the module half ensures the same type `vuint64m4_t` works through imported header units. Integration role is target builtin type/import serialization for RVV.
