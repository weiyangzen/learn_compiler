# Research: sources/llvm-project/bolt/include/bolt/Rewrite/DWARFRewriter.h

## Purpose

`DWARFRewriter.h` declares the component that updates DWARF debug information after BOLT has moved, split, folded, or rewritten code. It coordinates rewritten ranges, locations, address tables, string tables, compile/type units, DWO output, and accelerator/index sections.

## Important APIs and Data Structures

- `DWARFRewriter` owns a `BinaryContext &BC` and multiple debug-section writers.
- Writers include `DebugRangesSectionWriter`, `DebugRangeListsSectionWriter`, `DebugARangesSectionWriter`, `DebugStrWriter`, `DebugStrOffsetsWriter`, `DebugLocWriter`, and `DebugAddrWriter`.
- `GDBIndexTUEntry` records type-unit data for `.gdb_index`.
- Maps track per-CU loc/range/address writers, line-table patches, type-unit relocations, and GDB index entries.
- Public APIs include `updateDebugInfo()`, `updateLineTableOffsets()`, `writeDWOFiles()`, and `OverriddenSectionsMap`.
- Private helpers update DIE address ranges, convert low/high PC to ranges, finalize type/compile units, and build final debug sections.

## Control Flow

After code emission decisions are known, `updateDebugInfo()` drives debug rewriting. It updates address ranges in DIEs, writes or patches range/location/address data, finalizes type and compile units through DIE streaming, updates debug names and GDB index data, and emits DWO files where split DWARF is present. `updateLineTableOffsets()` later patches CU statement-list offsets based on assembler layout.

## Dependencies

The header depends on BOLT debug helpers (`DIEBuilder`, `DebugData`, `DebugNames`, `GDBIndex`), LLVM DWARF/DIE classes, `MCAssembler`, `MCContext`, output-file support, mutexes, maps, vectors, and optional values.

## Integration Points

`RewriteInstance` owns a `DWARFRewriter` when debug sections are updated. It consumes address-range information from `BinaryContext` and `BinaryFunction`, and produces replacement debug sections that are later written into the output binary.

## Risks

DWARF DIE pointers can be invalidated; `DWARFDieWrapper` exists to preserve copied DIE state. Version differences between legacy DWARF and DWARF 5 affect range, location, address, and string-offset formats. Split-DWARF handling must keep skeleton and DWO units synchronized. Threaded updates require correct locking around shared patch maps and writers.

## Test and Build Signals

Build signals include compilation with LLVM DWARF support. Behavioral signals include valid `.debug_info`, `.debug_line`, `.debug_ranges` or `.debug_rnglists`, `.debug_addr`, `.debug_names`, `.gdb_index`, and DWO output after rewriting; debugger line lookup should resolve moved functions and split functions correctly.
