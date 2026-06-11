# Research: sources/llvm-project/llvm/lib/Support/APFloat.cpp

Source group: `group-006379-d1ed87e53b7b`
Grouped report: `Docs/researches/groups/group-006379-d1ed87e53b7b_research.md`

## `sources/llvm-project/llvm/lib/Support/APFloat.cpp`

Implements LLVM’s arbitrary-precision floating-point engine behind `llvm::APFloat`, with two storage/algorithm backends: `detail::IEEEFloat` for single semantic formats and `detail::DoubleAPFloat` for PPC double-double. The file defines canonical floating-point semantics (`semIEEEhalf`, `semBFloat`, `semIEEEsingle`, `semIEEEdouble`, `semIEEEquad`, x87 extended, PPC double-double variants, multiple float8/float6/float4 formats), parsing/formatting, arithmetic, rounding, bitcasting, integer conversion, and cross-format conversion.

Important symbols/configuration:
- `APFLOAT_DISPATCH_ON_SEMANTICS` routes public `APFloat` operations to either `IEEEFloat` or `DoubleAPFloat` based on `usesLayout`.
- `APFloatBase::{EnumToSemantics, SemanticsToEnum, isRepresentableBy, isRepresentableAsNormalIn, semantics*}` centralize semantic metadata and layout-dependent capability checks.
- `fltSemantics` instances encode exponent bounds, precision, size, non-finite behavior, NaN encoding, zero/sign support; non-IEEE formats rely heavily on `fltNonfiniteBehavior` and `fltNanEncoding`.
- Core helpers for correctness-sensitive arithmetic include `lostFraction*`, `shiftRight`, `combineLostFractions`, `HUerrBound`, `ulpsFromBoundary`, and `powerOf5`.
- `IEEEFloat` owns the main implementation: normalization, special-case handling, arithmetic (`add/subtract/multiply/divide/remainder/mod/fusedMultiplyAdd`), string conversion, integer conversion, bitcast conversion, `next`, `frexp`, `scalbn`, NaN/Inf/zero constructors, and classification.
- `DoubleAPFloat` models PPC double-double as two IEEE doubles with canonicalization constraints (`abs(lo) <= ulp(hi)/2`, `roundTiesToEven(hi+lo)==hi`), plus custom add/mul/int conversion and many operations delegated through the legacy PPC double-double encoding.
- Public `APFloat` wrappers mostly dispatch or adapt storage transitions; `APFloat::Storage` is a manual tagged-union lifecycle layer.

Dependencies and integration role:
- Depends heavily on `llvm::APInt` low-level word operations (`tcAdd`, `tcSubtract`, `tcShiftLeft/Right`, `tcFullMultiply`, `tcMSB`, `tcLSB`, `tcExtract`, etc.); this file is effectively layered on APInt’s arbitrary-width integer machinery.
- Uses LLVM support types/utilities (`APSInt`, `ArrayRef`, `StringRef`, `StringSwitch`, `Expected/Error`, `raw_ostream`, hashing/FoldingSet support).
- Serves as the canonical floating-point semantics implementation used across LLVM/Clang for constant folding, parsing literals, serialization/bitcasts, integer<->FP conversion, and target-specific format support.

Risks / correctness hotspots:
- Many format-specific edge cases: NaN-only formats, formats without zero, negative-zero-as-NaN encodings, x87 pseudo-NaNs, PPC double-double canonicalization, and float8/float6 custom exponent rules. Small semantic mistakes can silently corrupt classification or rounding.
- Manual memory/state management in `IEEEFloat` and `APFloat::Storage` is nontrivial: dynamic significand allocation, union placement/destruction, semantics pointer rebinding during conversion.
- Arithmetic is tightly coupled to normalization and `lostFraction` propagation; regressions here would affect exactness flags, underflow/overflow behavior, and tie-breaking.
- Decimal conversion is sophisticated and approximation-sensitive (`powerOf5`, half-ulp error bounds, exponent fast paths). Comments explicitly note some approximations/FIXMEs.
- Several paths use sentinel return values or “fake status” (`opDivByZero` reused internally to mean “not a special case” in some flows), which is efficient but easy to misread during maintenance.
- Bitcast/import/export logic assumes exact semantic/layout correspondence; binary tooling or ABI work should scrutinize `convertIEEEFloatToAPInt`, `initFromIEEEAPInt`, x87, and PPC legacy handling.

Study notes:
- Read in layers: semantic descriptors and helpers first, then `IEEEFloat::normalize`, then special-case dispatch (`addOrSubtractSpecials`, `multiplySpecials`, etc.), then parsing/conversion code.
- `normalize()` is the central post-operation invariant restorer; understanding it clarifies most arithmetic behavior.
- String parsing splits into decimal and hexadecimal pipelines; decimal uses bignum decimal significands plus exponent rebasing, while hex parsing maps digits directly into significand storage.
- `DoubleAPFloat` is not just “two doubles”: it maintains a lattice/canonical form and sometimes falls back through `semPPCDoubleDoubleLegacy` for operations/serialization.
- For ABI/binary questions, focus on `bitcastToAPInt`, `initFromAPInt`, per-format `convert*APFloatToAPInt`, and the special semantics definitions near the top.
