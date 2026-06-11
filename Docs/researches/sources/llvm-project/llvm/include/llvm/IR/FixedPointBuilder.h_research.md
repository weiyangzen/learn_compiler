# Research: sources/llvm-project/llvm/include/llvm/IR/FixedPointBuilder.h

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/FixedPointBuilder.h`
Purpose: templated helper for lowering fixed-point arithmetic and conversions into LLVM IR using an `IRBuilder`-like interface.

Important symbols/configuration: `FixedPointBuilder<IRBuilderTy>` wraps a builder and implements conversion helpers (`CreateFixedToFixed`, `CreateFixedToInteger`, `CreateIntegerToFixed`, `CreateFixedToFloating`, `CreateFloatingToFixed`) and arithmetic/comparison/shift ops. It uses `FixedPointSemantics`, `APFixedPoint`, and saturation-aware intrinsics like `sadd_sat`, `smul_fix_sat`, `fptosi_sat`, etc. `Convert()` is the core routine handling scale changes, sign extension/truncation, and saturation clamping.

Dependencies/integration: depends on `IRBuilder`, integer/fp constants, fixed-point semantics classes, and LLVM intrinsics. It is a frontend/lowering utility rather than a core IR type.

Risks: semantics are subtle around signedness, padded unsigned saturation, scale adjustments, and right-shift rounding toward zero for signed integer conversion. It assumes the caller supplies correct `FixedPointSemantics`; there is little defensive validation.

Study notes: the most important design choice is “operate in a common widened semantic, then convert back.” Also note the difference between non-saturating integer ops built from generic IR and saturating ones lowered to explicit intrinsics.
