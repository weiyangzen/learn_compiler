# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerTracePC.h

## Purpose

`FuzzerTracePC.h` declares the `TracePC` coverage/value-profile engine and the helper tables used to turn instrumentation data into libFuzzer features.

## Important APIs and Data Structures

- `TableOfRecentCompares<T, kSize>` stores recent comparison operand pairs.
- `MemMemTable<kSize>` stores recent string/memory needles as `Word` entries.
- `TracePC::Module` partitions inline 8-bit counter ranges into page-aware regions.
- `TracePC::PCTableEntry` stores instrumented PC and PC flags.
- Core methods include `CollectFeatures()`, `ResetMaps()`, `ClearInlineCounters()`, `UpdateObservedPCs()`, `PrintCoverage()`, `SetFocusFunction()`, `AddValueForMemcmp()`, `RecordInitialStack()`, and `GetMaxStackOffset()`.
- Helper templates include `ForEachNonZeroByte()` and `CounterToFeature()`.

## Control Flow

Instrumentation initializes modules and PC tables, target execution updates counters/value maps, and `CollectFeatures()` walks enabled counter regions, extra counters, value-profile bits, and stack-depth information to emit feature IDs. When counter bucketing is enabled, nonzero counter values are mapped into AFL-style buckets.

## Dependencies

The header depends on `FuzzerDefs.h`, `FuzzerDictionary.h`, `FuzzerValueBitMap.h`, sets, and unordered maps. It uses platform attributes and utility helpers such as `HostToLE()` and `Log()`.

## Integration Points

The global `extern TracePC TPC` is shared by the fuzzer loop, mutation engine, merge logic, and sanitizer callback implementation. Recent compare tables are direct inputs to compare-guided dictionary mutation.

## Risks

Feature numbering depends on module order, counter region sizes, value-profile size, and stack-depth mapping. Region enablement and page partitioning are sensitive to sanitizer coverage table layout. `CollectFeatures()` is intentionally not inlined/sanitized in places to avoid instrumentation recursion and sanitizer interference.

## Test and Build Signals

Signals include correct feature counts with and without counter bucketing, valid PC table indexing, focus-function detection by symbolized name, and no mismatch errors between inline counters and PC tables.
