# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-target.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-target.c`
Purpose: tests that NEON and feature-specific intrinsics are accepted only inside functions with matching target attributes, and rejected otherwise.

Important symbols/configuration: uses function-level `__attribute__((target(...)))` for `dotprod`, `fullfp16`, `fp16fml`, `i8mm`, `bf16`, `f16mm`, `f16f32mm`, and architectural levels like `arch=armv8.1-a`, `armv8.3-a+fp16`, `armv8.5-a`. The `undefined` function intentionally calls all gated intrinsics without the required features and checks exact diagnostics such as `requires target feature 'dotprod'` or `'v8.3a'`.

Dependencies/integration: depends on `<arm_neon.h>` and Clang’s target-feature gating for always-inline intrinsic wrappers and builtin helpers. It covers both wrapper-level errors and builtin-specific messages like BF16 splat/load helpers.

Risks/study notes: this is an integration test for attribute parsing, target-feature propagation, and intrinsic availability. The BF16 section is particularly informative because some operations are accepted without extra diagnostics (`vcreate_bf16(10)`), while others require `bf16` explicitly.
