# Research: sources/llvm-project/llvm/lib/Support/ScaledNumber.cpp

Source group: `group-006389-6ea5993a0c73`
Grouped report: `Docs/researches/groups/group-006389-6ea5993a0c73_research.md`

## `sources/llvm-project/llvm/lib/Support/ScaledNumber.cpp`
- Implements fixed/scaled-number arithmetic helpers (`multiply64`, `divide32`, `divide64`, `compareImpl`) plus string formatting/printing for `ScaledNumberBase`.
- Depends on bit helpers (`countl_zero`, `countr_zero`), `APFloat`, and `raw_ostream`; `toString` does manual decimal expansion when possible and falls back to `APFloat::x87DoubleExtended` for extreme scales.
- Risks/study notes: rounding behavior is spread across `getRounded`/`getAdjusted` callers and bit-shift bookkeeping, so precision bugs will be subtle; many invariants are enforced only with asserts.
