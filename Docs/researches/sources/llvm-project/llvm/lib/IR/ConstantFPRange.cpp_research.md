# Research: sources/llvm-project/llvm/lib/IR/ConstantFPRange.cpp

Source group: `group-006345-5b3b0ebe0370`
Grouped report: `Docs/researches/groups/group-006345-5b3b0ebe0370_research.md`

## `sources/llvm-project/llvm/lib/IR/ConstantFPRange.cpp`
- Purpose: implements floating-point abstract ranges with inclusive `[Lower, Upper]` bounds plus explicit QNaN/SNaN membership bits.
- Important symbols: constructors for empty/full/singleton/NaN-only ranges, `makeAllowedFCmpRegion()`, `makeSatisfyingFCmpRegion()`, `makeExactFCmpRegion()`, `contains()`, `classify()`, set operations `intersectWith()`/`unionWith()`, transforms `abs()`, `negate()`, `cast()`, arithmetic `add()`/`sub()`/`mul()`/`div()`, `flushDenormals()`.
- Dependencies: built on `APFloat`, `FCmpInst::Predicate`, `FPClassTest`, and denormal-mode enums from `FloatingPointMode.h`.
- Integration role: provides FP range reasoning for analyses/transforms that need conservative value sets, especially around `fcmp`, NaN propagation, infinities, zeros, and denormal handling.
- Risks: semantics are intentionally conservative but still intricate: `-0` and `+0` are ordered specially by `strictCompare()`, NaN membership is tracked outside interval bounds, and several operations reason via sign-split approximations rather than exact sets. `cast()` returns full range on invalid conversion or NaN emergence, which may abruptly lose precision.
- Study notes: the core model is “interval over non-NaNs + NaN flags.” Pay special attention to helper functions `extendZeroIfEqual()`, `setNaNField()`, `removeInf()`, and `splitPosNeg()` because they encode most of the corner-case policy.
