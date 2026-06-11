# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vcmlaq.c

Source group: `group-005743-c34cc355f7ea`
Grouped report: `Docs/researches/groups/group-005743-c34cc355f7ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vcmlaq.c`
Purpose: tests complex multiply-accumulate intrinsics `vcmlaq*` for `f16` and `f32`, including rotations `0/90/180/270` and masked `_m` forms.

Important symbols/configuration: requires `+mve.fp`. All unmasked forms lower to `@llvm.arm.mve.vcmlaq.v8f16` or `.v4f32` with rotation encoded as immediate `i32 0..3`. Masked forms lower to `@llvm.arm.mve.vcmlaq.predicated.*` after predicate conversion. `POLYMORPHIC` verifies overloaded names like `vcmlaq_rot180`.

Dependencies: `arm_mve.h`; MVE FP complex MAC intrinsics; predicate materialization helpers.

Integration role: exercises Clang’s encoding of complex-rotation immediates for three-operand accumulate instructions and confirms polymorphic wrappers match typed names.

Risks: immediate rotation mapping is the key ABI detail; a front-end/header bug could still type-check while emitting the wrong rotation code. Coverage is only for `_m`, not `_x`, in the visible file.

Study notes: compare with `vcmulq.c`; this file shows the accumulate form’s operand order and absence of inactive merge operand in the predicated intrinsic signature.
