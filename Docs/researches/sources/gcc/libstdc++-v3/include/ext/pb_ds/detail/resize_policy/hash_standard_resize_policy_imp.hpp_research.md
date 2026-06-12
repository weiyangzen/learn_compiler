# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/resize_policy/hash_standard_resize_policy_imp.hpp

## Purpose
Implements the coordinator that combines a size policy with a trigger policy and forwards notifications between them.

## Important APIs/Data Structures
Primary functions/methods:
- `hash_standard_resize_policy`
- `m_size`
- `~hash_standard_resize_policy`
- `swap`
- `notify_find_search_start`
- `notify_find_search_collision`
- `notify_find_search_end`
- `notify_insert_search_start`
- `notify_insert_search_collision`
- `notify_insert_search_end`

## Control Flow
- Most methods simply forward notifications to the trigger policy, keeping this coordinator thin until a resize is actually needed.
- `get_new_size` asks the trigger whether the next natural resize is a grow or shrink and then delegates the concrete capacity choice to the size policy.
- `resize` walks upward to the next valid capacity, calls `do_resize`, and translates insertion failures into `resize_error` while restoring `m_size` on failure.

## Dependencies
- This header has no direct includes beyond the surrounding translation unit, so its effective dependencies are mostly macro definitions and template parameters supplied by earlier `pb_ds` headers.

## Integration Points
Integrates with `cc_hash_table` and `gp_hash_table` internals through a notification protocol: search-start/collision/end hooks, inserted/erased callbacks, and virtual `do_resize` entry points implemented by the concrete table.

## Risks
- A mismatch between trigger thresholds and actual table size can cause resize thrashing, missed growth, or infinite retries in host hash tables.

## Test/Build Signals
- Error signaling is header-defined here, so build/test coverage should include negative paths such as failed joins or invalid resize requests.
