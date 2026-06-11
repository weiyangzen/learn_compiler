# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCExpr.cpp

Source group: `group-006451-1610ab9d349b`
Grouped report: `Docs/researches/groups/group-006451-1610ab9d349b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCExpr.cpp`
- Purpose: implements AMDGPU-specific `MCExpr` variants used for assembler-time computations, special literal wrappers, and expression folding/known-bits simplification.
- Important symbols/config:
  - `AMDGPUMCExpr` stores `VariantKind` plus variadic arguments allocated from `MCContext`.
  - Printable variants include `or`, `max`, `extrasgprs`, `totalnumvgprs`, `alignto`, `occupancy`, `instprefsize`, `lit`, `lit64`.
  - Evaluation helpers: `evaluateExtraSGPRs`, `evaluateTotalNumVGPR`, `evaluateAlignTo`, `evaluateOccupancy`, `evaluateInstPrefSize`, all driven through `evaluateAsRelocatableImpl()`.
  - Utilities: `createExtraSGPRs`, `createTotalNumVGPR`, `createInstPrefSize`, `createLit`, `foldAMDGPUMCExpr`, `printAMDGPUMCExpr`, `isLitExpr`, `getLitValue`, `getExprKind`.
  - Folding uses `KnownBits` analysis over generic MC expression trees and AMDGPU-specific target expressions to simplify constants/identities.
- Dependencies: `AMDGPUBaseInfo`, MC expression/assembler/streamer APIs, `KnownBits`, HSA kernel descriptor constants, subtarget info.
- Integration role: enables assembler-time symbolic computations for AMDGPU metadata/resource fields and preserves custom literal syntax through MC layers.
- Risks:
  - Expression evaluation depends on `MCContext` subtarget availability; missing STI can reduce simplification precision.
  - Known-bits folding is intentionally partial and depth-limited; incorrect simplification would be very hard to diagnose because it changes emitted constants silently.
  - Custom variants like `occupancy` encode backend resource math into MC expression evaluation, so assembler/object behavior must stay aligned with codegen resource policy.
- Study notes: the key mental model is “MC-time resource arithmetic.” `lit/lit64` are wrappers used to preserve literal treatment, while the other variants compute kernel/resource metadata fields.
