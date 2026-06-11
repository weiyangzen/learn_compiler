# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/rvv-tuple-type.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/rvv-tuple-type.c`
Purpose: tests basic lowering semantics for RVV tuple types in locals, parameters, returns, and call forwarding. It shows both raw `-O0` behavior and the optimized form after `mem2reg`.

Important symbols/configuration: the central type is `__rvv_int32m1x2_t`, lowered as `target("riscv.vector.tuple", <vscale x 8 x i8>, 2)`. Functions `foo`, `bar`, `baz`, `qux`, and `quux` each isolate one tuple usage pattern.

Dependencies/integration role: this is a frontend/IR ABI test for tuple value passing. It documents that tuples are first-class IR values and that allocas vanish after promotion when possible.

Risks/study notes: `bar` returning an uninitialized tuple becomes `undef` after promotion, so the test intentionally reflects IR semantics rather than defined C behavior. This file is the cleanest minimal example for how RVV tuples are represented in signatures.
