# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-without-target-feature.cpp

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-without-target-feature.cpp`
Purpose: ensures NEON intrinsics diagnose correctly when optional features are enabled but `+neon` itself is absent.

Important symbols/configuration: compile line enables `+dotprod`, `+fullfp16`, `+fp16fml`, `+i8mm`, and `+bf16` but not `+neon`. The `undefined` function checks that most calls fail with `requires target feature 'neon'`, while some builtin helpers report combined requirements like `bf16,neon`.

Dependencies/integration: `<arm_neon.h>` under C++. It verifies that higher-level architectural extensions do not silently imply NEON in the frontend’s availability model.

Risks/study notes: this is a subtle gating test; regressions here would blur feature dependencies and produce misleading diagnostics. The file is also useful for seeing which APIs are wrapper-gated versus builtin-gated.
