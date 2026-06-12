# Research: sources/llvm-project/bolt/lib/Core/JumpTable.cpp

## Purpose

This file implements low-level `JumpTable` behavior for BOLT. It maps instruction addresses to jump-table entry ranges, replaces destination symbols, updates original table relocations, and prints jump-table contents and profile counts.

## Important APIs and Data Structures

- `JumpTable::JumpTable` initializes the `BinaryData` base and stores entry size, output entry size, table type, labels, and section.
- `getEntriesForAddress` returns the start/end entry indexes covered by a jump-table label or cloned table id.
- `replaceDestination` substitutes matching entry symbols within the address-selected range.
- `updateOriginal` rewrites output-section relocations for current entries.
- `print` emits table metadata, parent functions, absolute entry addresses, symbolic entries, and optional counts.
- Data members used here include `Entries`, `EntriesAsAddress`, `Labels`, `Parents`, `Counts`, `EntrySize`, `OutputEntrySize`, `Type`, and `Count`.

## Control Flow

`getEntriesForAddress` treats negative signed addresses as cloned jump-table ids and returns the whole table. Otherwise it computes the offset from table base, walks entries by `EntrySize`, and uses label offsets to find the subrange associated with the instruction address. `replaceDestination` calls that range helper and mutates entries that equal `OldDest`. `updateOriginal` iterates entries, chooses absolute or PC-relative x86 relocation type based on table kind, removes existing relocations when present, and adds updated relocations at each entry offset.

## Dependencies

The implementation depends on `JumpTable.h`, `BinaryFunction`, `BinarySection`, LLVM ELF relocation constants, command-line options for jump-table support/verbosity, and `BinaryContext` relocation state.

## Integration Points

Jump-table annotations on branch instructions identify these tables elsewhere in Core. `BinarySection` owns relocation removal/addition used during output rewriting. Parent `BinaryFunction` fragments provide print context. Profile counts can be attached per entry and printed for diagnostics.

## Risks

`updateOriginal` uses x86 relocation constants directly (`R_X86_64_64` and `R_X86_64_PC32`), so architecture-general behavior must be checked before reuse outside x86 paths. Address-to-range matching relies on label offsets and entry sizes being consistent with the discovered table. Negative-address clone-id handling is an implicit convention that can be surprising. `replaceDestination` mutates only entries in the selected range, so a wrong `JTAddress` may leave aliases unchanged.

## Test and Build Signals

Tests should cover normal and PIC tables, subtable labels inside larger tables, cloned table ids, destination replacement in a subrange, relocation replacement when `BC.HasRelocations` is true, and printed counts. Cross-architecture builds should flag any inappropriate x86-only relocation use.
