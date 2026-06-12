# Research: sources/llvm-project/bolt/lib/Core/GDBIndex.cpp

## Purpose

This file rewrites `.gdb_index` after BOLT changes DWARF compile-unit offsets and address ranges. It preserves the original symbol table and constant pool while rebuilding the CU list, optional type-unit list, address table, and CU-index references.

## Important APIs and Data Structures

- `GDBIndex::addGDBTypeUnitEntry` records `GDBIndexTUEntry` values under a mutex when a `.gdb_index` section exists.
- `GDBIndex::updateGdbIndexSection` performs the full parse/rewrite.
- `CUOffsetMap` maps original CU offsets to new `CUInfo` offsets and lengths.
- `DebugARangesSectionWriter` supplies current per-CU address ranges.
- `OffsetToIndexMap` maps original CU offsets to original index slots.
- `OriginalCUIndexToUpdatedCUIndexMap` remaps old indexes to the sorted rewritten CU list.

## Control Flow

`updateGdbIndexSection` exits if there is no `.gdb_index`. It parses and validates the version 7/8 header, derives table sizes from relative offsets, and checks CU count expectations while accounting for DWARF5 type-unit layout differences. It verifies original CU offsets against `DWARFContext`, records original offsets, computes the new address-table size from valid address ranges, and allocates a new section buffer with adjusted symbol-table and constant-pool offsets.

The function writes a sorted rewritten CU list using new debug-info offsets and lengths, writes a sorted TU list if present, emits a fresh address table with remapped CU indexes and only non-empty ranges, copies the original trailing symbol/constant-pool data, scans the original symbol table for constant-pool CU-vector offsets, patches CU indexes in those constant-pool vectors, and registers the new `.gdb_index` as a note section.

## Dependencies

The file depends on `GDBIndex.h`, `BinaryContext` accessors for `.gdb_index`, `DWARFContext`, `DebugARangesSectionWriter`, endian read/write helpers, LLVM containers, and process-level error reporting through `errs()` plus `exit(1)` for fatal format mismatches.

## Integration Points

`DIEBuilder`/debug emission produce the `CUOffsetMap` that this writer consumes. `DebugARangesSectionWriter` shares address-range data with `.debug_aranges`. `BinaryContext::registerOrUpdateNoteSection` installs the rewritten index into the output binary. Type-unit entries are accumulated from debug-info processing through `addGDBTypeUnitEntry`.

## Risks

The parser assumes `.gdb_index` header offsets are internally consistent and uses fatal exits for unsupported versions, CU count mismatch, CU offset mismatch, and unknown CU indexes. DWARF5 type-unit handling is complicated by differences among LLD and GDB versions, so skip logic is a compatibility hotspot. The code ignores invalid address ranges such as `[0, 0)` to avoid GDB issues; missing ranges can reduce debugger lookup quality. The new buffer is allocated with `new[]` and intentionally handed to `ExecutableFileMemoryManager` via registration.

## Test and Build Signals

Tests should cover `.gdb_index` versions 7 and 8, DWARF4 and DWARF5, split-DWARF with and without type units, GDB-generated and LLD-generated index layouts, reordered CU offsets, valid and zero-length address ranges, and constant-pool CU-index patching. A debugger smoke test with GDB symbol lookup is the most direct runtime signal.
