# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/cc_hash_table_map_/info_fn_imps.hpp

## Purpose
- Provides cheap container information queries and also repeats whole-container comparison helpers in this code-layout variant.

## Important APIs/Data Structures
- `size`, `max_size`, `empty`, `operator==`, `cmp_with_other`, and `operator!=`.
- Reads `m_num_used_e` for logical size and uses `find_key_pointer` for comparison-by-content.

## Control Flow
- The info accessors return cached counters directly, while equality comparison iterates the other container and probes this container for each key and mapped value.

## Dependencies
- Depends on `ranged_hash_fn`, `hash_eq_fn`, `types_traits`, allocator rebinding, optional `debug_map_base`, and a resize policy supplied as a template parameter.
- Bucket traversal and iterator state are shared through the local `entry` linked-list node type and `m_entries` bucket array.

## Integration Points
- These headers implement pb_ds collision-chaining hash maps and sets, with map-versus-set and stored-hash-versus-nonstored-hash differences selected by template indicators.
- Insert, find, erase, resize, and iterator helpers are tightly coupled through search notifications on the resize policy and equality/hash callbacks from the policy bases.

## Risks
- The presence of comparison code alongside size queries suggests include-layout churn across pb_ds versions; duplicated logic can drift if only one copy is maintained.

## Test/Build Signals
- Successful inclusion into pb_ds hash-table instantiations is the main build signal because the implementation is header-only.
- Debug-mode checks validate bucket accounting, key existence tracking, and optional stored-hash consistency; resize-policy notifications are also observable integration signals.
