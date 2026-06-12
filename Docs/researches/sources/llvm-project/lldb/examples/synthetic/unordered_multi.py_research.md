# Research: sources/llvm-project/lldb/examples/synthetic/unordered_multi.py

## Purpose
This LLDB synthetic provider displays libc++ unordered map/set and multi-map/multi-set contents by traversing the underlying hash table directly.

## Important APIs and Data Structures
`libcxx_hash_table_SynthProvider` stores `valobj`, `num_elements`, bucket metadata, begin pointer, max load factor, and an `elements_cache`. It implements `update`, `num_children`, `has_children`, `get_child_index`, and `get_child_at_index`. `_map_capping_size` limits displayed children.

## Control Flow
`update` drills into `__table_`, bucket list, compressed-pair fields, element count, and first node pointer. `get_child_at_index` lazily extends `elements_cache` by dereferencing linked nodes, reading `__value_` and `__hash_`, and advancing through `__next_`. It returns synthetic children named with index and hash value.

## Dependencies
The file imports `lldb` and uses `lldb.formatters.Logger.Logger()` even though the logger module is accessed through the `lldb` package. It depends on libc++ unordered container private field names.

## Integration Points
`__lldb_init_module` registers a regex synthetic provider for `std::__1::unordered_(multi)?(map|set)<...>` in the `libcxx` category. It complements broader libc++ formatter support.

## Risks
The regex and field traversal are tied to libc++ namespace and layout. Corrupted hash chains, layout changes, or missing logger setup can break display. Child count is capped, so large containers are intentionally truncated.

## Test/Build Signals
Validation should inspect unordered map, unordered multimap, unordered set, and unordered multiset values with empty, small, duplicate-key, and large contents. Check registration command execution, child count capping, hash labels, and absence of traversal hangs.
