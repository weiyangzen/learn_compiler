# Research: sources/llvm-project/clang/test/CodeGen/RISCV/attr-riscv-rvv-vector-bits-less-8-cast.c

Source group: `group-005177-d6252bc780cd`
Grouped report: `Docs/researches/groups/group-005177-d6252bc780cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/attr-riscv-rvv-vector-bits-less-8-cast.c`
Purpose: tests direct cast/return compatibility between fixed-length attributed boolean RVV types and their scalable counterparts for sub-byte boolean groups. It defines typedefs manually from `__rvv_bool*` builtins and checks that returning `vbool*` as `fixed_bool*` and back emits plain returns with matching scalable IR vector types. Important symbols are the `fixed_bool8/16/32/64_t` typedefs using `riscv_rvv_vector_bits(__riscv_v_fixed_vlen/N)` and the simple `from_*` / `to_*` functions. Integration role: validates that Clang treats these conversions as representation-compatible, at least for these boolean widths. Risks/study notes: only identity-style conversions are tested; no mixed-width reinterpretation or storage layout is covered.
