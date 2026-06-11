# Research: sources/llvm-project/clang/lib/Tooling/Refactoring/Rename/SymbolOccurrences.cpp

Source group: `group-005009-8f97c4c16e5b`
Grouped report: `Docs/researches/groups/group-005009-8f97c4c16e5b_research.md`

## `sources/llvm-project/clang/lib/Tooling/Refactoring/Rename/SymbolOccurrences.cpp`
- Purpose: constructs `SymbolOccurrence` storage from symbolic name pieces and source locations.
- Important symbols: `SymbolOccurrence::SymbolOccurrence(const SymbolName&, OccurrenceKind, ArrayRef<SourceLocation>)` computes `SourceRange`s by offsetting each location by the length of each `SymbolName` piece.
- Dependencies: relies on `SymbolName::getNamePieces()` and LLVM `ArrayRef`/`enumerate`; stores either one inline `SingleRange` or heap-allocated `MultipleRanges`.
- Integration: this is a low-level bridge between semantic rename matching and later replacement generation.
- Risks: heavy use of `assert` for size/emptiness invariants; length calculation is byte-count based from `std::string::size()`, so correctness assumes source spelling length matches raw byte offsets.
- Study notes: the inline-single-range fast path suggests occurrence storage is optimized for the common one-piece identifier case.
