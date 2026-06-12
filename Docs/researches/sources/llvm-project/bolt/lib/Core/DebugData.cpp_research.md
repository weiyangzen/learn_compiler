# Research: sources/llvm-project/bolt/lib/Core/DebugData.cpp

## Purpose

This file implements BOLT's low-level debug section writers and patch helpers. It emits rewritten `.debug_ranges`, `.debug_rnglists`, `.debug_aranges`, `.debug_addr`, `.debug_loc`, `.debug_loclists`, `.debug_str`, `.debug_str_offsets`, and `.debug_line` data, and provides utility routines for locating attributes and patching binary blobs.

## Important APIs and Data Structures

- `findAttributeInfo` locates a DWARF attribute value, offset, abbreviation, and byte size in an input DIE.
- `DebugRangesSectionWriter` writes legacy range lists and caches duplicate range vectors.
- `DebugRangeListsSectionWriter` writes DWARF v5 rnglists with offset arrays, base-address entries, and `DW_RLE_startx_length`.
- `DebugARangesSectionWriter` collects CU address ranges and emits `.debug_aranges`.
- `DebugAddrWriter` and `DebugAddrWriterDwarf5` assign address indexes and write `.debug_addr` contributions.
- `DebugLocWriter` writes legacy `.debug_loc`; `DebugLoclistWriter` writes legacy-style loclists for pre-v5 split paths and DWARF v5 `.debug_loclists`.
- `SimpleBinaryPatcher` accumulates offset-to-byte-sequence patches and applies them to a section string.
- `DebugStrOffsetsWriter` updates DWARF v5 string offset contributions.
- `DebugStrWriter` appends strings to `.debug_str` or `.debug_str.dwo`.
- `DwarfLineTable::emit` and helpers emit reconstructed or raw `.debug_line` tables and synchronize `.debug_line_str`.

## Control Flow

Range and location writers initialize per-section or per-CU buffers, append list entries as callers discover updated ranges, then finalize by prepending DWARF v5 headers and offset arrays when needed. Address writers collect address-to-index mappings lazily and write sorted index order, filling holes with zeroes. String-offset finalization reads an original contribution, applies index updates, writes a new contribution header and body, and patches the unit DIE's base attribute.

Line-table emission first avoids creating empty sections, optionally rebuilds `.debug_line_str` while preserving original offsets, switches to the DWARF line section, emits each CU table with its own DWARF version, and restores the context version. Line rows are emitted either from `MCDwarfLineEntry` collections or from original binary row sequences, explicitly handling end-of-sequence state.

## Dependencies

The file depends on `BinaryContext`, `DIEBuilder`, LLVM DWARF readers and line-table types, `MCStreamer`/`MCAssembler` emission APIs, endian writers, LEB128 utilities, and `SHA1`/standard containers. It uses `opts::Verbosity` for diagnostics and assumes little-endian output in several legacy writers.

## Integration Points

`DIEBuilder` calls these writers to patch DIE attributes such as `DW_AT_addr_base`, `DW_AT_loclists_base`, and `DW_AT_str_offsets_base`. `GDBIndex.cpp` consumes `DebugARangesSectionWriter` output when rebuilding `.gdb_index`. Rewriter/emitter code consumes buffers returned by range, location, string, and line writers. `DebugAddrWriter` is shared by rnglists and loclists so address indexes remain consistent within a CU.

## Risks

Many writers assume 64-bit addresses and often little-endian encoding; non-ELF64 or big-endian expansion would need review. `DebugLocWriter::LocSectionOffset` and `DebugLoclistWriter::LoclistBaseOffset` are static offsets, so ordering and per-thread use must be controlled carefully. DWARF v5 address finalization preserves unmodified address tables by reading original contributions; bad `AddrOffsetSectionBase` or extractor failures can silently skip updates. The line-string reconstruction asserts that new string offsets match original offsets, making malformed or noncanonical `.debug_line_str` risky.

## Test and Build Signals

Build coverage should include DWARF v4 and v5 configurations, split and non-split DWARF, and all writer classes referenced from headers. Runtime validation should compare `llvm-dwarfdump` output for ranges, loclists, addr bases, string offsets, and line tables after BOLT rewriting. Edge tests should include empty lists, duplicate ranges, unsorted ranges, reused string-offset bases, unmodified DWARF5 address sections, and line tables with end-of-sequence rows.
