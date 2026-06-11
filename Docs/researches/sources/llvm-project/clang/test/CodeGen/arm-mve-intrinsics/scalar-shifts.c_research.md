# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/scalar-shifts.c

Source group: `group-005741-c7660812f84d`
Grouped report: `Docs/researches/groups/group-005741-c7660812f84d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/scalar-shifts.c`
This file tests scalar MVE helper intrinsics for saturating, rounding, arithmetic, and logical shifts on 32-bit and 64-bit scalars. Unlike the other files, it only has one `RUN` line and no `POLYMORPHIC` coverage, indicating these are direct scalar builtins rather than overloaded vector APIs.

Important symbols are `asrl`, `lsll`, `sqrshr`, `sqrshrl`, `sqshl`, `sqshll`, `srshr`, `srshrl`, `uqrshl`, `uqrshll`, `uqshl`, `uqshll`, `urshr`, and `urshrl`. The 32-bit forms lower directly to single-result LLVM MVE intrinsics such as `llvm.arm.mve.sqrshr`. The 64-bit forms visibly split the input into low/high 32-bit halves, call tuple-return intrinsics like `llvm.arm.mve.asrl` or `llvm.arm.mve.sqrshrl`, then reconstruct the `i64` from the returned pair. Saturation-width variants are encoded as extra immediate operands, e.g. `sqrshrl(..., 64)` versus `sqrshrl_sat48(..., 48)`.

Dependencies are `<arm_mve.h>` and scalar LLVM MVE intrinsics returning either `i32` or `{i32, i32}`. Integration role: this file checks the ABI/lowering details for scalar helpers that still use MVE-specific IR contracts, especially multi-register 64-bit results. Risks: the tests are sensitive to how Clang lowers 64-bit values into halves and how tuple returns are reconstructed; they do not validate corner-case arithmetic results, only call shape and packing.

Study notes: this file is useful because it exposes the low-level calling convention style of some MVE scalar operations. The pair-return pattern is the main thing to remember when tracing these builtins through LLVM IR.
