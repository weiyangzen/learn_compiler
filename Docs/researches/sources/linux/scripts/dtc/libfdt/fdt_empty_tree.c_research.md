# Research: sources/linux/scripts/dtc/libfdt/fdt_empty_tree.c

## Purpose
`fdt_empty_tree.c` provides a convenience constructor for a valid, mutable empty device tree with just a root node.

## Important APIs/Data Structures
- `fdt_create_empty_tree(void *buf, int bufsize)` is the only function in the file.
- It uses the sequential-write API (`fdt_create()`, `fdt_finish_reservemap()`, `fdt_begin_node()`, `fdt_end_node()`, `fdt_finish()`) and then reopens the blob with `fdt_open_into()`.

## Control Flow
The function creates a sequential-write blob in the supplied buffer, terminates the reserve map, begins and ends the root node with an empty name, finishes the blob, and finally calls `fdt_open_into()` in place so the result is arranged as a normal version-17 read-write tree with the full caller-provided buffer size available.

## Dependencies
- Includes libfdt public and internal headers.
- Depends on sequential-write implementation in `fdt_sw.c` and read-write reformatting in `fdt_rw.c`.

## Integration Points
- Useful for callers that want to programmatically build a tree through read-write APIs rather than sequential APIs.
- Provides a minimal base tree for tests, tools, or overlay application experiments.

## Risks
- All intermediate steps operate in the same buffer; a too-small buffer returns the first negative libfdt error encountered.
- The function assumes the sequential-write lifecycle remains compatible with `fdt_open_into()` reopening.

## Test/Build Signals
- Build signal: links against `fdt_sw.c` and `fdt_rw.c`.
- Functional signal: after success, `fdt_check_header()` accepts the buffer, root path lookup succeeds, and read-write APIs can add properties or subnodes.
