# Research: sources/llvm-project/clang/test/Sema/aarch64-sme-intrinsics/acle_sme_zero.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme-intrinsics/acle_sme_zero.c`
Purpose: minimal argument-count and constant-immediate validation for ZA zeroing intrinsics.

Important symbols/configuration: `svzero_za()` is a no-argument intrinsic; passing either `0` or a variable `m` must produce “too many arguments”. `svzero_mask_za(m)` requires a constant integer.

Dependencies/integration: `<arm_sme.h>` with `+sme` and `+sve`. This file isolates a tiny API surface that would be noisy inside broader SME tests.

Risks/study notes: small but high-signal regression guard for wrapper prototypes and immediate constraints.
