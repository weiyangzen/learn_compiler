# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-multiply-by-scalar.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-multiply-by-scalar.c`
Purpose: checks lane-immediate validation for non-accumulating vector/scalar multiply intrinsics, including scalar-result forms.

Important symbols/configuration: covers `vmul_*`, `vmulq_*`, `vmuls_*`, `vmul_laneq_*`, `vmulq_laneq_*`, and `vmuls_laneq_*` for signed, unsigned, `f32`, and `f64`. The `f64` section is notable because 64-bit single-lane inputs only allow lane `0`, while `laneq` from `float64x2_t` allows `[0,1]`.

Dependencies/integration: `<arm_neon.h>`, `+neon`, `-verify`. The file adds coverage for scalar intrinsics like `vmuls_lane_f32` and `vmuld_lane_f64`, which stress a slightly different overload surface.

Risks/study notes: this file is a good map of how Clang models lane-immediate ranges across vector widths and scalar/vector return variants. If diagnostics move from wrapper-side checking to builtin-side checking, the same visible failures should still be preserved.
