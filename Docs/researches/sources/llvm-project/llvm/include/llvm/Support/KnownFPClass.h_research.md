# Research: sources/llvm-project/llvm/include/llvm/Support/KnownFPClass.h

Source group: `group-006235-11ef6d4f2a81`
Grouped report: `Docs/researches/groups/group-006235-11ef6d4f2a81_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/KnownFPClass.h`
Purpose: floating-point analogue of `KnownBits`, tracking possible IEEE class membership plus optional known sign. Important symbols: `KnownFPClass` with `FPClassTest KnownFPClasses` and `std::optional<bool> SignBit`; many predicates (`isKnownNeverNaN`, `cannotBeOrderedLessThanZero`, etc.); transform/propagation helpers for arithmetic, canonicalization, denormal handling, casts, rounding, transcendental ops, and min/max-like intrinsics. Dependencies: `FloatingPointMode.h`, forward decls for `APFloat`, `fltSemantics`, and `KnownBits`. Integration role: optimizer/analysis support for floating-point reasoning without full symbolic execution, especially where denormal mode and NaN/sign semantics matter. Risks/study notes: denormal-mode-dependent helpers are easy to misuse if caller ignores FTZ/DAZ semantics; `intersectWith`/`unionWith` naming is inverted relative to “possible classes” intuition unless you remember the field stores allowed classes; many operations are only declared here, so exact conservatism/precision must be checked in implementation.
