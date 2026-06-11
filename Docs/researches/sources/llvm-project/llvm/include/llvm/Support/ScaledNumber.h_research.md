# Research: sources/llvm-project/llvm/include/llvm/Support/ScaledNumber.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ScaledNumber.h`
- Purpose: substantial header-only scaled-number arithmetic package for representing unsigned `Digits * 2^Scale` values with saturating semantics and predictable integer-like behavior.
- Key symbols: namespace `ScaledNumbers` helper algorithms (`getRounded`, `getAdjusted`, `multiply64`, `divide64`, `compare`, `matchScales`, `getSum`, `getDifference`, lg helpers), base printing helpers `ScaledNumberBase`, and template class `ScaledNumber<DigitsT>` with arithmetic, scaling, comparisons, printing, and conversions.
- Dependencies/integration/risk: depends on `MathExtras`, `raw_ostream`, limits, tuples, and string conversion; most logic is inline and template-specialized for 32/64-bit digits. Risks: this is not IEEE floating point, uses saturation and non-canonical representations, and scale bounds are clamped to APFloat-like limits, so callers must understand the custom numeric model.
