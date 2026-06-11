# Research: sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_b16b16.cpp

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_b16b16.cpp`
Purpose: tests that SME2 BF16 scalar/vector clamp/min/max families are gated on `sve-b16b16`.

Important symbols/configuration: `test_b16b16` calls `svclamp_single_bf16_x2/x4`, `svmax*`, `svmaxnm*`, `svmin*`, and `svminnm*` on `svbfloat16_t`, `svbfloat16x2_t`, and `svbfloat16x4_t`. Every call expects `needs target feature sme,sme2,sve-b16b16`.

Dependencies/integration: compile line enables `+bf16`, `+sme`, `+sme2` but not `+sve-b16b16`, so the missing piece is isolated.

Risks/study notes: this file shows BF16 support is split: base `bf16` is insufficient for these SVE/SME2 operations.
