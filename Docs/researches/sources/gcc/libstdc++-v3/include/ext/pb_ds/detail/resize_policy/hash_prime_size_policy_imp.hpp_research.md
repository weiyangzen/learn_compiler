# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/resize_policy/hash_prime_size_policy_imp.hpp

## Purpose
Implements prime-capacity selection for hash tables that prefer modulo-friendly prime table sizes.

## Important APIs/Data Structures
Primary functions/methods:
- `hash_prime_size_policy`
- `swap`
- `get_nearest_larger_size`
- `if`
- `__throw_resize_error`
- `get_nearest_smaller_size`
Key enums/constants:
- `num_distinct_sizes_16_bit = 14, num_distinct_sizes_32_bit = 30, num_distinct_sizes_64_bit = 62, // The number of values is limited by the width of size_t.       // Maybe we could just use (__SIZE_WIDTH__ - 2) here. #if __SIZE_WIDTH__ >= 64       num_distinct_sizes =  num_distinct_sizes_64_bit #elif __SIZE_WIDTH__ >= 32       num_distinct_sizes =  num_distinct_sizes_32_bit #else       num_distinct_sizes =  num_distinct_sizes_16_bit #endif`

## Control Flow
- Key entry points in this file are `hash_prime_size_policy, swap, get_nearest_larger_size, if, __throw_resize_error, get_nearest_smaller_size`.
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
