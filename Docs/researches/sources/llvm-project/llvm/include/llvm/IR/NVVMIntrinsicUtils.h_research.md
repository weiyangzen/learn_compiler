# Research: sources/llvm-project/llvm/include/llvm/IR/NVVMIntrinsicUtils.h

Source group: `group-006216-c3638583c681`
Grouped report: `Docs/researches/groups/group-006216-c3638583c681_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/NVVMIntrinsicUtils.h`
Purpose: NVVM/NVPTX intrinsic metadata helper header. It centralizes enum definitions and intrinsic-ID classification helpers for codegen/legalization logic.

- Important symbols: enums for TMA reduction, CTA group, tcgen05 MMA/collector usage, and tensormap element/layout/swizzle/fill modes. Print helpers stringify immediate operands for some enums.
- The inline predicates map `Intrinsic::ID` sets to semantic properties: FTZ behavior, signedness, NaN handling, rounding mode, denormal mode, and special fmin/fmax/xorsign_abs behavior.
- Dependencies: relies on `IntrinsicsNVPTX.h` IDs, `APFloat` rounding modes, `DenormalMode`, and LLVM `Constant` printing helpers. This is target-specific IR support, not generic optimizer code.
- Integration role: consumers can decode an NVVM intrinsic into precise semantic knobs without duplicating huge switch tables. This is important for accurate lowering, constant evaluation, and target-aware transformations.
- Risks: exhaustive switches end in `llvm_unreachable`; any new intrinsic variant added elsewhere but not reflected here becomes a hard failure path. The header is also repetitive, so drift across related helper functions is a maintenance hazard.
- Study notes: group the helpers by operation family (`f2i/d2i`, `fmin/fmax`, unary math, `rcp`, `add`, `mul`, `div`, `fma`) rather than memorizing individual intrinsic names.
