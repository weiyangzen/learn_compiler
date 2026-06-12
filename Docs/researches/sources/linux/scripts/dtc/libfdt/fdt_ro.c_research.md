# Research: sources/linux/scripts/dtc/libfdt/fdt_ro.c

## Purpose
`fdt_ro.c` implements libfdt's read-only query surface for flattened device tree blobs. It retrieves strings, nodes, properties, reserve-map entries, aliases, symbols, paths, phandles, string-list entries, parent/depth information, and compatibility matches without modifying the blob.

## Important APIs/Data Structures
- String APIs: `fdt_get_string()`, `fdt_string()`.
- Phandle APIs: `fdt_find_max_phandle()`, `fdt_generate_phandle()`, `fdt_get_phandle()`, `fdt_node_offset_by_phandle()`.
- Reserve APIs: `fdt_num_mem_rsv()`, `fdt_get_mem_rsv()`.
- Node APIs: `fdt_subnode_offset*()`, `fdt_path_offset*()`, `fdt_get_name()`, `fdt_get_path()`, `fdt_parent_offset()`, `fdt_node_depth()`.
- Property APIs: `fdt_first_property_offset()`, `fdt_next_property_offset()`, `fdt_get_property*()`, `fdt_getprop*()`.
- String-list and compatibility APIs: `fdt_stringlist_*()`, `fdt_node_check_compatible()`, `fdt_node_offset_by_compatible()`.

## Control Flow
Most functions begin with `FDT_RO_PROBE()` or rely on lower-level checked helpers. Node searches iterate through the structure block with `fdt_next_node()` and depth tracking. Property lookups scan properties immediately after a node until a non-property tag is reached. Path lookup handles aliases for non-absolute paths, splits path components, and repeatedly calls subnode lookup. String-list helpers validate NUL termination within the property length before counting, searching, or returning entries.

## Dependencies
- Includes libfdt environment, public format/API headers, and internal helpers.
- Depends on low-level traversal and offset validation from `fdt.c`.
- Uses endian-safe internal loads (`fdt32_ld_`, `fdt64_ld_`) and public unaligned loads where necessary.

## Integration Points
- Provides the query API consumed by dtc utilities, overlay application, read-write functions, and external libfdt users.
- `fdt_overlay.c` heavily relies on symbol, path, phandle, and property lookup here.
- Read-write code often calls these functions before mutating the matched object.

## Risks
- Several searches are linear and may rescan properties for each node; large trees can have noticeable lookup cost.
- Older FDT versions before 16 need special data alignment handling for property values.
- Some APIs return errors through output length parameters when returning `NULL`, so callers must preserve and interpret `lenp`.
- Alias resolution and unit-address-insensitive node matching can be ambiguous if tree naming is not disciplined.

## Test/Build Signals
- Build signal: public libfdt API compiles and exposes read-only functions declared in `libfdt.h`.
- Functional signal: known DTBs return correct paths, parent offsets, property values, aliases, symbols, reserve entries, and compatible-node matches.
- Robustness signal: malformed strings, bad offsets, unterminated string lists, invalid phandles, and truncated blobs return the documented negative `FDT_ERR_*` values.
