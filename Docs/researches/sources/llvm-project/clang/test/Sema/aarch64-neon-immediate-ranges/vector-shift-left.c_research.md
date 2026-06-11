# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-shift-left.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/vector-shift-left.c`
Purpose: validates immediate ranges for many left-shift NEON intrinsics, including saturating, widening, scalar, insert, and polynomial variants.

Important symbols/configuration: the file covers `vshl*`, `vqshl*`, `vqshlu*`, `vshll*`, `vsli*`, and scalar forms like `vshld_n_s64`, `vqshlb_n_s8`, `vslid_n_u64`. Most left-shift ranges are `[0, bits-1]`. A prominent comment documents an exception: widening left-shifts currently do not test the upper bound because `vcvt_f32_bf16` uses an out-of-bounds `vshll_n_s16`, forcing weaker checking elsewhere.

Dependencies/integration: `<arm_neon.h>` with `+neon`; pure Sema `-verify` coverage. The comment links this file to BF16 intrinsic implementation details elsewhere in the NEON headers/builtins.

Risks/study notes: the documented weakened behavior is the key risk; this file intentionally leaves a semantic gap for widening left-shift upper bounds. Study the distinction between arithmetic left shift, saturating left shift, left-shift-and-insert, and widening left shift, because each family has separate scalar/vector spellings and range rules.
