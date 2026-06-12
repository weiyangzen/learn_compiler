# Research: sources/linux/scripts/dtc/libfdt/fdt.c

## Purpose
`fdt.c` implements libfdt's core low-level blob validation, tag traversal, header sizing, structure-block pointer lookup, node iteration, string search, and blob relocation. It is the common substrate used by read-only, read-write, sequential-write, and overlay code.

## Important APIs/Data Structures
- `fdt_ro_probe_()` performs the minimal probe used by `FDT_RO_PROBE`.
- `fdt_header_size_()` and `fdt_header_size()` compute version-dependent header size.
- `fdt_check_header()` validates magic, alignment, version, totalsize, and block bounds.
- `fdt_offset_ptr()` safely maps structure-block offsets to pointers.
- `fdt_next_tag()` decodes `FDT_BEGIN_NODE`, `FDT_PROP`, `FDT_END_NODE`, `FDT_NOP`, and `FDT_END`.
- `fdt_check_node_offset_()` and `fdt_check_prop_offset_()` validate offsets for internal callers.
- `fdt_next_node()`, `fdt_first_subnode()`, and `fdt_next_subnode()` implement hierarchy traversal.
- `fdt_find_string_len_()` searches a string table, and `fdt_move()` relocates a blob.

## Control Flow
Most exported routines first perform alignment, magic, or version checks unless the configured `FDT_ASSUME_MASK` permits skipping them. `fdt_next_tag()` is the central parser: it reads the current tag, advances across node names or property payloads with version-specific alignment, and reports the next structure offset. `fdt_next_node()` repeatedly consumes tags and maintains depth until it finds the next begin-node or reaches the end.

## Dependencies
- Includes `libfdt_env.h`, `fdt.h`, `libfdt.h`, and `libfdt_internal.h`.
- Uses internal alignment helpers, endian helpers, header accessor macros, and assumption controls.
- Provides internal helpers consumed by `fdt_ro.c`, `fdt_rw.c`, `fdt_sw.c`, `fdt_wip.c`, and `fdt_overlay.c`.

## Integration Points
- Every libfdt module depends on this file for validating input and walking structure tags.
- Read-write operations use `fdt_check_node_offset_()`/`fdt_check_prop_offset_()` before splicing.
- Overlay code relies on `fdt_next_node()` and subnode traversal macros declared in `libfdt.h`.

## Risks
- Assumption flags can remove safety checks; enabling `ASSUME_VALID_DTB` or stronger masks requires trusted, prevalidated blobs.
- Integer overflow and signed/unsigned conversions are central concerns in offset and length arithmetic.
- Older FDT versions require special property alignment handling, so changing traversal logic can break backward compatibility.
- `fdt_move()` copies only after `FDT_RO_PROBE`; it is not a full structural validator.

## Test/Build Signals
- Build signal: all libfdt translation units compile against these internal functions.
- Validation signal: malformed magic, misaligned buffers, truncated block ranges, and unsupported versions return the documented negative `FDT_ERR_*` values.
- Traversal signal: `fdt_next_node()` depth results match known trees containing properties, nested nodes, NOPs, and final `FDT_END`.
