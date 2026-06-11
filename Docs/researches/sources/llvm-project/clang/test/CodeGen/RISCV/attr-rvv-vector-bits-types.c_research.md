# Research: sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-types.c

Source group: `group-005178-7b7c45cb37b3`
Grouped report: `Docs/researches/groups/group-005178-7b7c45cb37b3_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-types.c`
- Purpose: exhaustive layout/ABI inventory for valid fixed-width RVV aliases, structs, unions, globals, arrays, locals, and local arrays across VLENs 64/128/256/512/1024.
- Important symbols/config: huge matrix of RVV base typedefs (`mf8` through `m8`, ints/uints/floats/bools), fixed aliases using `riscv_rvv_vector_bits`, `DEFINE_STRUCT`, `DEFINE_UNION`, global declarations, and dummy function `f()` to force allocas.
- Dependencies/integration: depends entirely on frontend type lowering for `__rvv_*` types and `__riscv_v_fixed_vlen`; no RVV builtins are called. `FileCheck` validates emitted LLVM IR type spellings, global definitions, and allocas.
- Observed behavior: fixed RVV types become plain fixed LLVM vectors in memory/object layout. Bool types are represented as byte vectors rather than `<... x i1>` objects, with granularity and alignment widening as VLEN grows. Fractional LMUL types (`mf2/mf4/mf8`) only appear in local arrays here.
- Risks/study notes: this is the key reference file for memory representation rules. It shows that “same semantic RVV family” does not imply same storage kind as scalable IR vectors, and that bool storage is especially non-obvious. Good file for building a size/alignment mental model.
