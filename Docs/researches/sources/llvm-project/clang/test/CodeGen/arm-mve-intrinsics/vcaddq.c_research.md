# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vcaddq.c

Source group: `group-005743-c34cc355f7ea`
Grouped report: `Docs/researches/groups/group-005743-c34cc355f7ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vcaddq.c`
Purpose: exhaustive CodeGen coverage for MVE complex add intrinsics `vcaddq*`, including rotation forms `rot90` and `rot270`, across integer and floating vector widths, plus masked `_m` and “don’t care inactive lanes” `_x` variants.

Important symbols/configuration: `RUN` lines require `thumbv8.1m.main`, `+mve.fp`, hard float ABI, and test both direct typed intrinsics and generic overloads via `-DPOLYMORPHIC`. `CHECK` patterns verify lowering to `@llvm.arm.mve.vcaddq.*` and `@llvm.arm.mve.vcaddq.predicated.*`; rotation is encoded as immediate `i32 0/1` in the second intrinsic argument, while the first immediate stays `i32 1` in all visible cases. `_m` variants feed an explicit `inactive` vector, `_x` variants pass `undef`.

Dependencies: `arm_mve.h`; LLVM MVE intrinsics; predicate materialization helper `@llvm.arm.mve.pred.i2v.*`.

Integration role: confirms Clang’s MVE header overloads, typed entry points, predicate conversion, and rotation encoding agree with the LLVM IR ABI for complex-add instructions.

Risks: large repetitive matrix means maintenance errors can hide in copy-paste; the rotation/control immediates are easy to regress silently; `_m` vs `_x` semantics depend on preserving `inactive` vs `undef` exactly.

Study notes: use this file as the reference for MVE predication conventions in tests: `mve_pred16_t` is zero-extended to `i32`, converted to lane masks, then threaded into predicated intrinsics. Compare typed and polymorphic forms to understand header overload resolution.
