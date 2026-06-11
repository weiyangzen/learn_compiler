# Research: sources/llvm-project/llvm/include/llvm/ADT/APSInt.h

Source group: `group-006150-cd513295ff4b`
Grouped report: `Docs/researches/groups/group-006150-cd513295ff4b_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/APSInt.h`
Purpose: thin signedness-aware wrapper around `APInt`, giving arbitrary-width integers that remember whether they should be interpreted as signed or unsigned.

Important symbols/configuration:
- `APSInt : public APInt` adds one bit of state: `IsUnsigned`.
- Arithmetic/comparison operators preserve and require matching signedness.
- `extend`, `extOrTrunc`, `operator>>`, `%`, `/`, and relational operators select signed or unsigned `APInt` behavior based on `IsUnsigned`.
- `compareValues` handles width/signedness mismatches by extending operands and special-casing negative signed values.

Dependencies:
- Directly depends on `APInt`; uses LLVM `StringRef`, `FoldingSetNodeID`, `raw_ostream`, and `DenseMapInfo`.

Integration role:
- Common frontend/semantic-analysis type for integer literals and constant expressions where sign interpretation matters.
- Bridges `APInt`’s raw-width semantics to language-level “signed vs unsigned” reasoning.

Risks:
- Many operators assert matching signedness; mixed-signed APSInt usage must go through `compareValues` or explicit normalization.
- `APSInt::get(int64_t)` returns a signed 64-bit value, while `getUnsigned` is separate; choosing the wrong constructor can silently alter semantics.
- Inheritance from `APInt` means base-class APIs remain accessible even when they bypass signedness intent.

Study notes:
- The class is intentionally small; most real behavior lives in `APInt`.
- `compareValues` is the key routine to read for understanding cross-width/cross-signedness comparisons.
- Treat this as a semantic wrapper, not a separate arithmetic implementation.
