# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/resize_policy/hash_exponential_size_policy_imp.hpp

## Purpose
Implements an exponential size policy for hash tables, usually stepping through multiplicative capacities.

## Important APIs/Data Structures
Primary functions/methods:
- `hash_exponential_size_policy`
- `m_start_size`
- `m_grow_factor`
- `swap`
- `get_nearest_larger_size`
- `while`
- `if`
- `__throw_insert_error`
- `get_nearest_smaller_size`
- `__throw_resize_error`

## Control Flow
- Key entry points in this file are `hash_exponential_size_policy, m_start_size, m_grow_factor, swap, get_nearest_larger_size, while`.
- The implementation is header-only, so callers instantiate these templates inline and control flow is composed directly into the owning container's mutation or query path.
- Most state changes are guarded by debug assertions or trace macros rather than separate runtime validation layers.

## Dependencies
- This header has no direct includes beyond the surrounding translation unit, so its effective dependencies are mostly macro definitions and template parameters supplied by earlier `pb_ds` headers.

## Integration Points
Integrates with `cc_hash_table` and `gp_hash_table` internals through a notification protocol: search-start/collision/end hooks, inserted/erased callbacks, and virtual `do_resize` entry points implemented by the concrete table.

## Risks
- A mismatch between trigger thresholds and actual table size can cause resize thrashing, missed growth, or infinite retries in host hash tables.

## Test/Build Signals
- Error signaling is header-defined here, so build/test coverage should include negative paths such as failed joins or invalid resize requests.
