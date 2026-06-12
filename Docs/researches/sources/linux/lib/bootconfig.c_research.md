# Research: sources/linux/lib/bootconfig.c

## Purpose
`bootconfig.c` parses Extra Boot Config (XBC) text into an init-time tree of key and value nodes. It also provides traversal, lookup, key composition, embedded bootconfig access, and cleanup helpers.

## Important APIs and Data Structures
- Public APIs include `xbc_get_info()`, `xbc_root_node()`, `xbc_node_index()`, parent/child/next/data accessors, `xbc_node_find_subkey()`, `xbc_node_find_value()`, `xbc_node_compose_key_after()`, `xbc_node_find_next_leaf()`, `xbc_node_find_next_key_value()`, `_xbc_exit()`, and `xbc_init()`.
- Embedded config API under `CONFIG_BOOT_CONFIG_EMBED`: `xbc_get_embedded_bootconfig()`.
- Global init state: `xbc_nodes`, `xbc_node_num`, `xbc_data`, `last_parent`, parser error state, and brace stack.
- Tree nodes use compact indexes rather than direct pointers for parent/child/next links.

## Control Flow
`xbc_init()` validates size/state, copies input into mutable init memory, allocates the node array, parses text, verifies the tree, and returns the node count. Parsing uses delimiter scanning and handlers for key-only statements, key-value assignments, append/override operators, arrays, comments, and braces. Lookups traverse key nodes by dot-separated components; iteration finds leaf keys in depth-first order.

## Dependencies
The file depends on `linux/bootconfig.h`, string/ctype helpers, errno, init memory allocation via memblock in kernel builds, and libc allocation in the tools parser build. Embedded data comes from `bootconfig-data.S`.

## Integration Points
Early boot code uses `xbc_init()` to parse bootconfig payloads. Tools under `tools/bootconfig` reuse this parser for sanity testing. Callers use node traversal APIs to read boot-time configuration as hierarchical key/value data.

## Risks
- All parser storage is init-time memory; consumers must respect lifetime rules.
- Parser state is global and single-instance; repeated initialization requires `_xbc_exit()`.
- Dot-separated keys, arrays, and `:=`/`+=` semantics are subtle and need compatibility tests.
- The listed source contains duplicated lines in `xbc_node_find_value()` and `xbc_parse_array()` that appear to be syntax/build blockers if present literally.

## Test/Build Signals
- Build both kernel and tools/bootconfig users.
- Parser tests should cover empty input, oversized input, comments, quotes, arrays, nested braces, repeated keys, `=`, `:=`, `+=`, invalid keywords, unclosed braces, and key length/depth limits.
- Compile checks should catch the apparent duplicate-line syntax defects in this subset.
