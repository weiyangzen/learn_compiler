# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vcvt_anpm.c

Source group: `group-005743-c34cc355f7ea`
Grouped report: `Docs/researches/groups/group-005743-c34cc355f7ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vcvt_anpm.c`
Purpose: tests alternative rounding-mode conversion intrinsics from FP to integer: away (`vcvta`), minus infinity (`vcvtm`), nearest (`vcvtn`), plus infinity (`vcvtp`), each in signed/unsigned, `f16`/`f32`, plus `_m` and `_x` predicated variants.

Important symbols/configuration: `+mve.fp`, hard float ABI, and polymorphic test mode for `_m` wrappers. Plain forms lower to distinct target intrinsics `@llvm.arm.mve.vcvta.*`, `vcvtm.*`, `vcvtn.*`, `vcvtp.*`; signedness is encoded as immediate `i32 0/1`. Predicated merge forms pass `inactive`; `_x` forms pass `undef`.

Dependencies: `arm_mve.h`; predicate conversion helpers; MVE conversion intrinsics specialized by rounding mode.

Integration role: verifies Clang preserves the exact rounding-mode opcode family rather than approximating with generic casts, which matters for instruction selection and architectural semantics.

Risks: the main risk is mixing up signedness or rounding-mode immediates, since the test matrix is structurally repetitive. `_x` coverage exists mostly as typed forms in the visible source rather than overloaded ones.

Study notes: use this alongside `vcvt.c`: `vcvt.c` covers default/scaled conversion semantics; this file isolates architecturally distinct rounding instructions.
