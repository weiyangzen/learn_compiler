# Research: sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-codegen.c

Source group: `group-005178-7b7c45cb37b3`
Grouped report: `Docs/researches/groups/group-005178-7b7c45cb37b3_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-codegen.c`
- Purpose: broader codegen regression test for fixed-length RVV globals, locals, pointer dereference, array decay, masked arithmetic, and bool-mask materialization.
- Important symbols/config: fixed aliases for `int32m1/m2`, `int16m4`, `int8m8`, `bool1/4/32`; globals like `global_vec`, `global_vec_m2`, `global_bool*`; functions `test_bool1`, `test_bool4`, `test_bool32`, pointer/array helpers, and `test_cast*`.
- Dependencies/integration: includes `<riscv_vector.h>`; RVV builtins lower to `llvm.riscv.vmand` and masked/unmasked `llvm.riscv.vadd`; bridging uses `llvm.vector.insert/extract`, plus mask byte-vector bitcasts and subvector extraction for `bool32`.
- Observed behavior: fixed globals are stored in IR as fixed vectors, then converted to scalable vectors at use sites; `bool32` is especially notable because a 1-byte fixed object becomes `<vscale x 8 x i1>` via bitcast and is then sliced down to `<vscale x 2 x i1>`.
- Risks/study notes: the file stresses corner cases where memory representation and register representation differ. Pointer and array tests confirm ordinary C object semantics still work for fixed RVV types, but through inserted/extracted fixed vectors rather than first-class scalable memory objects.
