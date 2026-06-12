# Research: sources/linux/tools/perf/util/genelf_debug.c

## Purpose
`genelf_debug.c` generates minimal DWARF v2 debug sections for JIT ELF files. It converts JIT dump debug entries into `.debug_line`, `.debug_info`, and `.debug_abbrev` sections.

## Important APIs and Data Structures
- `jit_add_debug_info` is the public entry that adds debug sections to an existing libelf object.
- `struct buffer_ext` is a growable byte buffer used to assemble section contents.
- `struct debug_line_header` and `struct compilation_unit_header` model packed DWARF headers.
- Emit helpers write fixed-width values, strings, signed/unsigned LEB128, standard opcodes, extended opcodes, file definitions, address changes, and line changes.
- `jit_process_debug_info` normalizes entry addresses and builds the three debug buffers.

## Control Flow
`jit_add_debug_info` initializes three buffers, calls `jit_process_debug_info`, then creates new libelf sections for `.debug_line`, `.debug_info`, and `.debug_abbrev`. Line generation starts with a set-address opcode, walks `struct debug_entry` records, emits filename changes and either compact special opcodes or explicit advance/copy opcodes, then emits end-of-sequence. Finally, `elf_update` writes the finished ELF.

## Dependencies
The file depends on libelf, DWARF constants, JIT dump `struct debug_entry` and `debug_entry_next`, `genelf.h` constants such as `GEN_ELF_TEXT_OFFSET`, Linux zalloc/compiler helpers, and libc allocation/string/error APIs.

## Integration Points
`genelf.c` calls `jit_add_debug_info` when libdw support is enabled and debug entries are available. Symbolizers and source-line reporting consume the generated DWARF sections from the JIT ELF.

## Risks
The DWARF emitted is intentionally minimal and version-specific. Buffer append failures are not always propagated by every emit helper, so allocation errors can be hard to distinguish. `jit_process_debug_info` mutates the input debug entries by subtracting `code_addr`. Header lengths are patched after buffer growth and depend on packed layout offsets.

## Test and Build Signals
Build requires libdw/DWARF constants and libelf. Runtime validation should use `readelf --debug-dump` or equivalent to inspect generated line tables, verify repeated filename handling, address normalization, line advancement, and source-line lookup for JIT symbols.
