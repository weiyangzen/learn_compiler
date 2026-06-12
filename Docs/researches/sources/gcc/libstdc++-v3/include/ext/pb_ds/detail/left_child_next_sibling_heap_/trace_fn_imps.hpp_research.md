# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/left_child_next_sibling_heap_/trace_fn_imps.hpp

## Purpose
- Adds optional structural tracing for the heap, including node metadata when present.

## Important APIs/Data Structures
- Defines `trace`, recursive `trace_node`, and `trace_node_metadata` overloads for real metadata vs `null_type`.

## Control Flow
- `trace()` starts at the root; `trace_node()` emits indentation by level, prints the node value, optionally prints metadata, then recurses into children before advancing siblings.

## Dependencies
- Depends on `std::cerr`, node metadata type dispatch via `type_to_type`, and correct tree links.
- Includes: none directly in this file.

## Integration Points
- Compiled only under `PB_DS_LC_NS_HEAP_TRACE_` and used for manual structural diagnostics.

## Risks
- Recursive tracing can be large and noisy; if metadata stream output is not defined the trace may not compile for custom metadata types.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/left_child_next_sibling_heap_/left_child_next_sibling_heap_.hpp`.
- Optional tracing is compiled only when the matching `PB_DS_*_TRACE_` macro is defined.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_LC_NS_HEAP_TRACE_, PB_DS_CLASS_T_DEC.
- Source size is 93 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
