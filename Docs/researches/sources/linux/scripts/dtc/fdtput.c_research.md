# Research: sources/linux/scripts/dtc/fdtput.c

## Purpose
`fdtput` writes property values to an existing flattened device tree blob or creates nodes in it. It encodes command-line values into binary FDT property data.

## Important APIs/Data Structures
`enum oper_type` distinguishes property writes from node creation. `struct display_info` stores operation, type, element size, verbosity, and auto-path behavior. Core helpers are `encode_value()`, `store_key_value()`, `create_paths()`, `create_node()`, and `do_fdtput()`.

## Control Flow
`main()` parses `-c`, `-p`, `-t`, `-v`, and `-h`, validates filename and required node/property arguments, then calls `do_fdtput()`. Property writes optionally create path components, encode values, and call `fdt_setprop()`. Node creation either creates exact child nodes or recursively creates missing path components. Successful operations rewrite the same DTB file.

## Dependencies
It depends on libfdt mutation APIs, local `util.h` helpers, `getopt`, and standard C library APIs. Type parsing is shared with `fdtget` through `utilfdt_decode_type()`.

## Integration Points
This utility is a scriptable DTB editor used by developers and tests. It operates directly on binary blobs without a full DTS round trip.

## Risks
The tool writes in place and does not expand the blob if `fdt_setprop()` lacks space; the TODO list notes packing and free-space controls are missing. `create_node()` temporarily modifies the node path string by writing a NUL, which is safe only because arguments are mutable `argv` storage. Two-byte numeric type support is incomplete in `encode_value()`: non-4-byte integers fall into one-byte storage.

## Test/Build Signals
Signals are successful rewritten blobs, expected values visible via `fdtget`, verbose decoding output, and libfdt errors for missing paths or space. Tests should cover string values, byte/int values, create-node mode, auto-path mode, missing arguments, and insufficient DTB space.
