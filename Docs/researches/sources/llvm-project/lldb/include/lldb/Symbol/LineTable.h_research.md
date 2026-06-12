# Research: sources/llvm-project/lldb/include/lldb/Symbol/LineTable.h

## Purpose
`LineTable.h` declares LLDB's per-compile-unit line table abstraction. It maps file addresses to source file indexes, line/column positions, and statement/basic-block/prologue/epilogue markers so address resolution, breakpoint placement, stepping, and source display can move between machine code and source locations.

## Important APIs and Data Structures
The main class is `lldb_private::LineTable`, owned by a `CompileUnit *`. It exposes insertion APIs (`InsertLineEntry`, `AppendLineEntryToSequence`, `InsertSequence`), address lookup APIs (`lower_bound`, `GetLineEntryIndexRange`, `FindLineEntryByAddress`), source lookup APIs (`FindLineEntryIndexByFileIndex`, `FindLineEntriesForFileIndex`), dumping/description APIs, and range extraction via `GetContiguousFileAddressRanges`.

`LineTable::Entry` is the compact row representation. It stores `file_addr`, a 27-bit line, 16-bit column and file index, plus bitfields for statement, basic block, prologue end, epilogue begin, and terminal entry. `LineTable::Sequence` batches entries before insertion and is move-only to avoid accidental copying of row vectors. `FileAddressRanges` and `FileRangeMap` use LLDB range containers for contiguous ranges and linked line table construction.

## Control Flow
Producers append or insert raw line rows, optionally grouping rows into `Sequence` objects. The table maintains address-order semantics and uses comparison helpers over row fields to order ambiguous entries at the same address, deliberately preferring prologue-end and terminal flags in reverse order for those fields. Address queries first identify row indexes, then convert an internal `Entry` into a public `LineEntry`.

The templated `FindLineEntryIndexByFileIndexImpl` scans rows from `start_idx`, skips terminal rows, filters by file index through a caller-provided matcher, and returns either an exact line/column match or the closest following line when exact matching is not required. The function only writes a result when a `LineEntry *` is supplied.

## Dependencies
This header depends on `Address`, `AddressRange`, `ModuleChild`, `Section`, `SourceLocationSpec`, `LineEntry`, `RangeMap`, `SymbolContextList`, and LLDB core forward declarations. It uses standard `std::vector`, `std::function`, and range containers from `lldb/Utility`.

## Integration Points
`LineTable` sits between `SymbolFile` parsers, `CompileUnit` support-file tables, `SymbolContext` resolution, and source breakpoint/stepping logic. `LinkLineTable` supports remapping file address ranges, likely for linked or optimized code views. `FindLineEntriesForFileIndex` integrates with `SymbolContextList` to return source matches as debugger contexts.

## Risks
Rows use narrow bitfields for line and file index storage; very large line numbers or support-file indexes need careful handling by producers. Terminal entries are intentionally skipped in source lookup, so incorrect terminal flags can hide real lines. The closest-line fallback can choose a later line that is outside the intended function if callers use broad file indexes. Internal `Entry` objects contain file addresses rather than full `Address` values, making section remapping correctness dependent on conversion helpers and compile-unit/module state.

## Test/Build Signals
Build signals are compile-time compatibility with LLDB core address, range, and symbol-context types. Behavioral tests should cover address-to-line lookup, file/line lookup with exact and inexact `SourceLocationSpec`, terminal row skipping, same-address row ordering, sequence insertion, contiguous range extraction, and linked line table remapping.
