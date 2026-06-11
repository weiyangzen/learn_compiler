# Research: sources/llvm-project/clang/test/Sema/riscv-rvv-vector-exp-ops.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/riscv-rvv-vector-exp-ops.c`
Negative test for `__builtin_elementwise_exp` and `exp2` on a RVV type from `<riscv_vector.h>`. The expected error is that the builtin requires scalar/vector floating-point types, so this likely guards an implementation gap or deliberate exclusion for these RVV opaque vector types.
