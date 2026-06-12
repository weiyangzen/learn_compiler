# Research: sources/linux/tools/perf/util/jitdump.h

## Purpose
Defines the on-disk jitdump format consumed by perf's JIT injection code.

## Important APIs/Data Structures
Defines magic values, alignment helpers, header version, flags, `struct jitheader`, record IDs, common `struct jr_prefix`, LOAD/CLOSE/MOVE/DEBUG_INFO/UNWINDING_INFO record layouts, `union jr_entry`, and helpers `debug_entry_next()` and `debug_entry_file()`.

## Control Flow
Writers emit a header followed by variable-sized prefixed records. Readers inspect `jr_prefix::id` and `total_size`, cast to the matching union member, then use flexible arrays for symbol names, code bytes, debug entries, or unwind data.

## Dependencies
Depends on C time/stdint headers and string handling for inline debug-entry helpers.

## Integration Points
Shared contract between JIT runtimes that write dump files and perf tooling that parses them into ELF/MMAP records.

## Risks
The structs describe a binary file ABI, so field order, sizes, and alignment are compatibility-critical. Flexible arrays require careful bounds checks in readers. Reserved flags must stay rejected unless implemented.

## Test/Build Signals
Build signal is inclusion by both parser and potential writer code. Compatibility tests should parse sample jitdump files for version 1, swapped magic, arch timestamp flags, all record types, padding/alignment, and repeated debug entries.
