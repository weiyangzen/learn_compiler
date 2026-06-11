# Research: sources/llvm-project/clang/test/Sema/riscv-rvv-explicit-casts-fixed-size.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/riscv-rvv-explicit-casts-fixed-size.c`
Positive test that fixed-length RVV vector types created with `riscv_rvv_vector_bits(__riscv_v_fixed_vlen)` can be explicitly cast to/from various RVV scalable types when lane counts line up. It uses macro-generated cast functions across float/int 32/64-bit types. Integration role is explicit cast legality between VLS and VLA RVV representations.
