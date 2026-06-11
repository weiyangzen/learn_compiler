# Research: sources/llvm-project/llvm/include/llvm/IR/ConstantFPRange.h

Source group: `group-006198-c29000c69479`
Grouped report: `Docs/researches/groups/group-006198-c29000c69479_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/ConstantFPRange.h`
- Declares `llvm::ConstantFPRange`, an interval-plus-NaN-flags abstraction for floating-point value sets.
- Representation is `[Lower, Upper]` with inclusive bounds plus `MayBeQNaN`/`MayBeSNaN`; `[inf, -inf]` is the canonical empty set, and wrapping ranges are explicitly unsupported.
- Important constructors/helpers: `getEmpty`, `getFull`, `getFinite`, `getNonNaN`, `getMayBeNaN`, `getNaNOnly`, and FCmp-derived region builders `makeAllowedFCmpRegion`, `makeSatisfyingFCmpRegion`, and `makeExactFCmpRegion`.
- Operational APIs cover containment, single-element detection, sign-bit classification, `classify()`, set ops (`intersectWith`, `unionWith`), transforms (`abs`, `negate`, `getWithoutNaN`, `getWithoutInf`, `cast`), arithmetic (`add/sub/mul/div`), and `flushDenormals`.
- Integration role: range analysis for FP values, especially for constrained reasoning around `fcmp`, flags like `nnan`/`ninf`, and APFloat semantics preservation.
- Risks/study notes: exact representability is intentionally limited, so some APIs return supersets/subsets or `std::nullopt`; handling of `-0`, infinities, NaNs, and denormals is explicit and worth close study because it differs from integer-range conventions.
