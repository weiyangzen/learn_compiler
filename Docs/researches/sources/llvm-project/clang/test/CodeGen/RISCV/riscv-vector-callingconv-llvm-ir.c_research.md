# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-vector-callingconv-llvm-ir.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-vector-callingconv-llvm-ir.c`
- Purpose: validates LLVM IR calling convention/lowering for `riscv_vector_cc` and `riscv_vls_cc` in C.
- Important symbols/config: tests plain vector CC calls, default/non-default VLS ABI widths, unsupported-element fallback cases, large vector by-reference passing, tuple lowering for structs/arrays of vectors, and prolog/epilog reconstruction.
- Dependencies: `<riscv_vector.h>`; RUNs compare `+v` vs `+zve32x`; checks include `riscv_vector_cc`, `riscv_vls_cc(N)`, and `target("riscv.vector.tuple", ...)`.
- Integration role: major ABI contract test connecting source attributes, fixed-size vector types, RVV scalable IR coercions, and tuple ABI machinery.
- Risks: extremely sensitive to ABI rules, tuple intrinsic names, and struct coercion decisions; any representation tweak will require broad updates.
- Study notes: key boundary cases are “too large” aggregates passed indirectly and unsupported element-feature combinations coerced to raw byte scalable vectors.
