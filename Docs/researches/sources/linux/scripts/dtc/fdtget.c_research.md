# Research: sources/linux/scripts/dtc/fdtget.c

## Purpose
`fdtget` reads property values, property names, or subnode names from a flattened device tree blob. It is a small libfdt command-line frontend.

## Important APIs/Data Structures
`enum display_mode` selects value, property-list, or subnode-list behavior. `struct display_info` stores requested type, element size, mode, and default value. Core helpers are `show_data()`, `list_properties()`, `list_subnodes()`, `show_data_for_item()`, and `do_fdtget()`.

## Control Flow
`main()` parses `-t`, `-p`, `-l`, `-d`, and `-h`, validates filename and node/property argument grouping, then calls `do_fdtget()`. The operation reads the blob, resolves each node path, and either lists properties/subnodes or retrieves a property and formats it as string or numeric data.

## Dependencies
It depends on libfdt (`fdt_path_offset`, `fdt_getprop`, property iteration, tag iteration, endian conversion, and error strings) plus local `util.h` helpers such as `utilfdt_read()`, `utilfdt_decode_type()`, and printable-string detection.

## Integration Points
This utility is built with DTC tooling and is useful in scripts, tests, and build diagnostics needing to inspect DTB contents without decompiling the full tree.

## Risks
The numeric display path casts unaligned byte pointers to `uint32_t *` for 4-byte reads, which may matter on strict-alignment hosts. Subnode traversal has a fixed `MAX_LEVEL` of 32. Default values can hide missing paths/properties in scripts if used carelessly.

## Test/Build Signals
Signals include expected stdout values, property lists, subnode lists, and libfdt error messages on stderr. Tests should cover strings, string lists, 1/2/4-byte numeric output, missing defaults, malformed type strings, deep nodes, and odd argument counts.
