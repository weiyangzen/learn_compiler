# Research: sources/llvm-project/llvm/include/llvm/ADT/StringRef.h

Source group: `group-006155-134b27f98158`
Grouped report: `Docs/researches/groups/group-006155-134b27f98158_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/StringRef.h`
- Purpose: non-owning immutable string slice used pervasively across LLVM as the default string-view type.
- Important symbols: constructors from C strings, `std::string`, and `std::string_view`; broad API for comparison, case-insensitive and numeric comparison, searching, splitting/trimming, numeric parsing, copying into allocators, and conversion to `std::string_view`; `StringLiteral` is a constexpr literal wrapper; `DenseMapInfo<StringRef>` provides sentinel keys.
- Dependencies/integration: used throughout ADT; interoperates with `SmallVectorImpl<StringRef>`, `APInt`, `function_ref`, `xxhash`, and dense maps.
- Risks: does not own storage, so lifetime bugs are easy if persisted beyond backing buffers; constructors allow null C-string to produce empty view but explicitly delete `nullptr`; many heavy methods are only declared here and defined out-of-line.
- Study notes: separate the cheap inline slice operations (`substr`, `consume_front`, `trim`, `split` pair) from the parsing/search APIs with `LLVM_ABI` bodies elsewhere; sentinel empty/tombstone pointer values matter for dense-map usage.
