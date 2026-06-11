# Research: sources/llvm-project/clang/test/Sema/riscv-rvv-lax-vector-conversions.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/riscv-rvv-lax-vector-conversions.c`
Checks how `-flax-vector-conversions={none,integer,all}` affects implicit conversions between RVV fixed-length, GNU vector, and scalable RVV types. The comments encode expected diagnostics per mode, especially distinguishing element-kind conversions from LMUL/shape mismatches that should always fail. Study this for conversion-policy boundaries.
