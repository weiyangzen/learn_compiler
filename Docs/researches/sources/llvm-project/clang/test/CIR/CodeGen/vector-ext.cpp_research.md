# Research: sources/llvm-project/clang/test/CIR/CodeGen/vector-ext.cpp

Source group: `group-005064-2ce078f64c9a`
Grouped report: `Docs/researches/groups/group-005064-2ce078f64c9a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/vector-ext.cpp`
Purpose: exhaustive CIR codegen coverage for Clang `ext_vector_type` vectors, checked against both CIR-lowered LLVM IR and the legacy Clang LLVM path (`OGCG`) on `x86_64-unknown-linux-gnu`.

Important symbols/configuration: typedefs like `vi4`, `vi6`, `uvi4`, `vf4`, `vd2`, `vh4`; globals `vec_a`..`vec_e`; functions `foo`..`foo24`, logical helpers, and `ternary_expression_with_vec_cond`. The test exercises `cir.alloca`, `cir.const_vector`, `cir.vec.create`, `cir.vec.extract`, `cir.vec.insert`, `cir.shift`, `cir.vec.cmp`, `cir.vec.shuffle`, `cir.vec.shuffle.dynamic`, `cir.cast`, `cir.vec.splat`, `cir.vec.ternary`, and volatile-free vector boolean lowering.

Dependencies/integration role: depends on `FileCheck`, `%clang_cc1`, CIR emission, CIR-to-LLVM lowering, and the LLVM vector ISA model. It acts as a semantic parity suite between ext-vector frontend semantics and CIR lowering.

Risks: this file intentionally records backend mismatches, so it is a regression surface for parity bugs. Visible examples include `undef` vs `poison` in dynamic shuffle construction, and the final vector-conditional `OGCG` path using `icmp slt` against zero while CIR/LLVM use `icmp ne` against zero. `_Float16` arithmetic is widened to `float` then truncated, so legalization changes can easily break checks.

Study notes: the file is organized by feature families: global initialization, local init forms, indexing and element assignment, unary/binary/compare ops, shuffles, builtin conversions, scalar shift splats, logical operators, `!`, `__extension__`, and vector-valued ternary selection. `ext_vector_type(3)` and `(6)` also make it useful for odd-lane alignment and non-power-of-two shuffle behavior.
