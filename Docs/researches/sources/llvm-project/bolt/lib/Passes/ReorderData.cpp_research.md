# Research: sources/llvm-project/bolt/lib/Passes/ReorderData.cpp

## Purpose

`ReorderData.cpp` implements data-section reordering from memory-access profile information. It moves hot global data symbols into a reordered hot section or, eventually, in-place order to improve locality.

## Important APIs/Data Structures

- `ReorderData::runOnFunctions()` is the pass entry point.
- `BinaryDataCounts` accumulates memory event counts by atomic root `BinaryData`.
- `DataOrder` is an ordered vector of `(BinaryData *, count)` pairs.
- `assignMemData()` scans `MemoryAccessProfile` annotations and prints section-level memory stats.
- `sortedByCount()` orders by access density and size/address tie-breakers.
- `sortedByFunc()` orders by hot function users and access density.
- `setSectionOrder()` assigns output locations and calls `BinarySection::reorderContents()`.
- `markUnmoveableSymbols()` protects private or overlapping symbols from movement.

## Control Flow

The pass exits unless relocations are available and `--reorder-data` names sections. It also requires basic jump-table support. It gathers memory access counts from instruction annotations, resolves requested sections or defaults, validates that each section is data and non-TLS, and marks unsafe symbols unmoveable.

For each section, it builds an order using either count or function-user mode. It optionally prints the hot order, then either creates a new `.hot` section with the original output name and renames the old section to `.bolt.org...`, or falls through to the not-yet-supported in-place path. `setSectionOrder()` filters moveable atomic non-jump-table symbols, respects symbol/byte limits, aligns hot symbols to at least 16 bytes, updates sub-symbol locations, and reports event coverage and hot bytes.

## Dependencies

The pass depends on `BinaryContext`, `BinarySection`, `BinaryData`, memory profile annotations, relocation support, jump-table support level, and command-line options for section names, algorithm, symbol filters, and size limits.

## Integration Points

It integrates with memory profiling generated earlier in BOLT, section registration/output naming, binary data output locations, and relocation-aware emission. Function-based ordering uses profiled hot basic blocks and excludes memory objects that are themselves functions.

## Risks

Data reordering requires relocations; without them, references cannot be safely updated. Jump-table handling is limited to basic support. Private or overlapping symbols can leak data across symbol boundaries, so they are marked unmoveable. In-place reordering is explicitly warned as unsupported, and sections with unmoveable symbols fall back to splitting.

## Test/Build Signals

Useful signals include `--reorder-data=default` or explicit section names, memory profile annotations, hot `.rodata`/`.data` symbols, jump tables, overlapping symbols, private compiler symbols, and symbol include/exclude filters. Runtime output includes memory stats, algorithm selection, reorder event coverage, hot byte counts, and warnings for missing/unsupported sections or jump-table mode.
