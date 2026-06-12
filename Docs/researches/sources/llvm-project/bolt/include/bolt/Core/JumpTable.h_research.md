# Research: sources/llvm-project/bolt/include/bolt/Core/JumpTable.h

## Purpose
`JumpTable.h` declares BOLT's low-level IR representation for jump tables in a binary. It records original and symbolic entries, embedded labels, dynamic counts, ownership by functions, and the level of jump-table transformation support enabled by the pipeline.

## Important APIs and Data Structures
`JumpTableSupportLevel` describes disabled, in-place, moved, split, and aggressive support levels. `JumpTable` derives from `BinaryData` and has `JumpTableType` values for normal and PIC tables. `JumpInfo` records count and misprediction data per entry. Important fields include entry sizes, table type, split state, symbol entries, original address entries, offset-to-label map, per-entry counts, total count, and parent functions.

APIs include `getSize`, `getFirstLabel`, `getEntriesForAddress`, `isJumpTable`, `replaceDestination`, `updateOriginal`, and `print`. Construction is private and reserved for `BinaryContext`.

## Control Flow
During disassembly, jump-table data starts from absolute addresses and labels. After analysis, symbolic `Entries` become the canonical representation and original addresses are invalidated. Transformations may replace destinations, split or move tables, update original data for in-place rewriting, and emit debug output through `print`.

## Dependencies
The header depends on `BinaryData`, `BinarySection`, `BinaryFunction`, `MCSymbol`, raw streams, vectors, maps, and LLVM small vectors through included BOLT types.

## Integration Points
Jump tables integrate with indirect-branch analysis in `MCPlusBuilder`, `BinaryContext` ownership and creation, block layout and hot/cold splitting, profile counts, and code emission. MC instructions reference jump tables through MCPlus annotations.

## Risks
Embedded jump tables with labels at nonzero offsets complicate entry range lookup and destination replacement. `EntriesAsAddress` being invalid after disassembly requires clients to switch to symbols at the right time. Split tables with multiple parent functions can create ownership and count attribution issues. Output entry size may differ from input entry size, affecting emitted layout.

## Test and Build Signals
Signals include switch/jump-table disassembly tests, PIC jump-table tests, hot/cold jump-table splitting tests, and profile-guided table layout tests. Assertions around label offset zero and mispatched destinations are important runtime indicators.
