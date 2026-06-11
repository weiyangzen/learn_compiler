# Research: sources/llvm-project/clang/test/CodeGen/RISCV/attr-riscv-rvv-vector-bits-less-8-call.c

Source group: `group-005177-d6252bc780cd`
Grouped report: `Docs/researches/groups/group-005177-d6252bc780cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/attr-riscv-rvv-vector-bits-less-8-call.c`
Purpose: verifies function-call lowering when `riscv_rvv_vector_bits` is used for fixed-length boolean RVV types whose width is less than 8 bits per logical element grouping. It defines `fixed_bool32_t` and `fixed_bool64_t` from scalable `vbool*` types, then calls `__riscv_vmand` in fixed/fixed, fixed/scalable, and scalable/scalable combinations, checking VL calculation against `__riscv_v_fixed_vlen`. Important configuration is `-mvscale-min/max=1` vs `2`, which changes the expected VL immediates while keeping IR result types stable. Integration role: this checks Clang’s ability to interoperate fixed-length attributed RVV types with scalable builtin APIs at call sites. Risks/study notes: the subtle point is that the C type is fixed-length-attributed, but the lowered IR remains scalable vectors with different VL operands; that distinction is the core behavior under test.
