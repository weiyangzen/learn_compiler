# Research: sources/llvm-project/llvm/include/llvm/ADT/APFixedPoint.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/APFixedPoint.h`
- Purpose: arbitrary-precision fixed-point semantics and value operations, analogous to `APInt`/`APSInt`/`APFloat`.
- Important symbols/config: `FixedPointSemantics` encodes width, LSB weight/scale, signedness, saturation, and unsigned padding; dense-map/hash support; `APFixedPoint` wraps `APSInt` plus semantics and provides conversion, arithmetic, shifts, negation, integer/float conversion, string/print, comparison, extrema/epsilon, and constructors from int/float values.
- Dependencies/integration: depends on `APSInt`, hashing, `SmallString`, `raw_ostream`, and forward `APFloat`/`fltSemantics`; suitable for constexpr-like semantic reasoning in frontends or constant evaluation.
- Risks/study notes: semantics are richer than “legacy” fixed-point assumptions, and the header calls that out with `isValidLegacySema()`. Saturation, padding-bit behavior, and overflow reporting are part of the contract, so reading implementation details would be necessary before relying on arithmetic edge cases.
