# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/resize_policy/hash_load_check_resize_trigger_size_base.hpp

## Purpose
Provides the small base classes that optionally cache the current table size for load-based triggers.

## Important APIs/Data Structures
Declared classes/structs:
- `hash_load_check_resize_trigger_size_base`
Primary functions/methods:
- `hash_load_check_resize_trigger_size_base`
- `swap`
- `set_size`
- `get_size`
Representative type aliases:
- `typedef Size_Type size_type`
- `typedef Size_Type size_type`

## Control Flow
- Key entry points in this file are `hash_load_check_resize_trigger_size_base, swap, set_size, get_size`.
- The implementation is header-only, so callers instantiate these templates inline and control flow is composed directly into the owning container's mutation or query path.
- Most state changes are guarded by debug assertions or trace macros rather than separate runtime validation layers.

## Dependencies
- This header has no direct includes beyond the surrounding translation unit, so its effective dependencies are mostly macro definitions and template parameters supplied by earlier `pb_ds` headers.

## Integration Points
Integrates with `cc_hash_table` and `gp_hash_table` internals through a notification protocol: search-start/collision/end hooks, inserted/erased callbacks, and virtual `do_resize` entry points implemented by the concrete table.

## Risks
- A mismatch between trigger thresholds and actual table size can cause resize thrashing, missed growth, or infinite retries in host hash tables.

## Test/Build Signals
- This is template code with header-only definitions, so successful compilation of representative instantiations is itself an important build signal.
