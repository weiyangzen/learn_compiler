# Research: sources/llvm-project/lldb/tools/yaml2macho-core/LCNoteWriter.cpp

## Purpose
Serializes Mach-O `LC_NOTE` commands and payloads for loaded binary metadata and addressable-bits metadata in generated core files.

## Important APIs/data structures
Exports `create_lc_note_binary_load_cmd` and `create_lc_note_addressable_bits`. It uses `Binary`, `AddressableBits`, `CoreSpec`, `lldb_private::UUID`, Mach-O `note_command`, and utility functions `add_uint32`/`add_uint64`.

## Control flow
Each function appends payload bytes first, records the unpadded payload size, pads the shared payload vector to 4-byte alignment, and appends a Mach-O `LC_NOTE` load command with owner string, file offset, and payload size. Binary notes encode version, UUID bytes, address/slide sentinel pairs, and optional name.

## Dependencies
Depends on `LCNoteWriter.h`, `Utility.h`, LLDB UUID support, and LLVM Mach-O constants. It also uses C string functions for fixed 16-byte note names.

## Integration points
Called by `yaml2macho.cpp` during both the sizing pass and final emission pass. The load command bytes become part of the Mach-O header command area; payload bytes are written later in the file.

## Risks
The `spec` parameter is currently unused, so CPU-specific note validation is absent. UUID parsing assumes the input string yields the intended byte sequence. Fixed note owner names must fit the 16-byte Mach-O field. Payload padding affects following note offsets.

## Test/build signals
Signals are binary compatibility with LLDB's Mach-O core note readers and correct offset/size values when multiple LC_NOTEs are emitted. Build requires `lldbUtility` for UUID.
