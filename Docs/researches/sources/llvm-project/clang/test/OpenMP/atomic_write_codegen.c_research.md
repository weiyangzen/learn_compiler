# Research: sources/llvm-project/clang/test/OpenMP/atomic_write_codegen.c

Source group: `group-005845-d9b635053e8c`
Grouped report: `Docs/researches/groups/group-005845-d9b635053e8c_research.md`

## `sources/llvm-project/clang/test/OpenMP/atomic_write_codegen.c`
- Purpose: IR/codegen test for OpenMP `atomic write` lowering across scalars, complex types, vector lanes, bit-fields, and memory orders.
- Important symbols/config: same type matrix as read test; checks for `store atomic`, `__atomic_store`, `cmpxchg` for subobject writes, and `__kmpc_flush` for `seq_cst`.
- Dependencies: x86 target registration, `clang_cc1 -emit-llvm`, `FileCheck`, PCH replay, and libatomic/runtime helpers.
- Integration role: verifies direct atomic stores for whole supported objects, helper-based stores for complex/large types, and CAS loops when writing a subfield requires read-modify-write of containing storage.
- Risks: brittle to IR/legalization changes, especially around packed bit-fields and vector element stores; the exact memory-order spelling in IR is locked by checks.
- Study notes: complements the read/update tests by showing that “write” to a bit-field or vector element is not a plain store to that subobject but a CAS over the container object.
