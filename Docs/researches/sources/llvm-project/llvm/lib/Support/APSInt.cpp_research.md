# Research: sources/llvm-project/llvm/lib/Support/APSInt.cpp

Source group: `group-006380-356297037217`
Grouped report: `Docs/researches/groups/group-006380-356297037217_research.md`

## `sources/llvm-project/llvm/lib/Support/APSInt.cpp`
- Purpose: implements `APSInt`, a thin `APInt` wrapper that also carries signedness.
- Important symbols: `APSInt::APSInt(StringRef)` parses a decimal string, overestimates bit width, constructs a temporary `APInt`, then truncates to minimal width using `getSignificantBits()` for negatives or `getActiveBits()` for non-negatives; `Profile` folds signedness into `FoldingSet` identity before delegating to `APInt::Profile`.
- Dependencies/configuration: depends on `APSInt.h`, `APInt` behavior, `FoldingSet`, and `StringRef`; uses `assert` for input validity.
- Integration role: provides “value + signedness” semantics for clients that must preserve whether an integer should be interpreted as signed or unsigned, instead of just storing raw bits.
- Risks: parsing logic here is decimal-only and depends on an approximate bit-width formula before truncation. Semantics differ intentionally for negative vs positive strings, so width-sensitive callers need to understand that distinction.
- Study notes: the constructor is the main implementation detail; most behavior is inherited from `APInt`.
