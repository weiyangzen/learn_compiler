# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_vector_selx2.c

Source group: `group-005119-10c5050d2673`
Grouped report: `Docs/researches/groups/group-005119-10c5050d2673_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_vector_selx2.c`
Purpose: verifies `svsel_*_x2` selection operations over tuple vectors using `svcount_t` predicates.

Important symbols/config:
- Uses `#include <arm_sme.h>` but the predicate input type is `svcount_t`, not `svbool_t`.
- Macro is the short two-argument overloaded selector.
- All functions are `__arm_streaming`; no ZA state is involved.
- Coverage spans:
  - 8-bit: signed/unsigned/mfloat8
  - 16-bit: signed/unsigned/f16/bf16
  - 32-bit: signed/unsigned/f32
  - 64-bit: signed/unsigned/f64
- IR uniformly lowers to `@llvm.aarch64.sve.sel.x2.*` with `target("aarch64.svcount")` predicate input.

Dependencies/integration role:
- Connects the ACLE `svcount_t` predicate model to tuple `sel` intrinsics across multiple element types.
- Also indirectly checks that floating and integer tuple ABIs share the same predicate plumbing.

Risks/study notes:
- Because the predicate type is special IR state, this file is useful for spotting regressions in `svcount_t` lowering beyond arithmetic tests.
- Only `x2` forms are visible here; broader tuple arities would need separate coverage.
