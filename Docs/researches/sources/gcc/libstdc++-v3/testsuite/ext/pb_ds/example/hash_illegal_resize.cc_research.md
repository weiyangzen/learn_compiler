# Research: sources/gcc/libstdc++-v3/testsuite/ext/pb_ds/example/hash_illegal_resize.cc

## Purpose
This example shows the case where a hash-based container object is resized to a value which it cannot accommodate at runtime. Illegal runtime resizes cause an exception.

## Important APIs/Data Structures
- `gp_hash_table< int, int, int_hash, equal_to<int>, // Combining function. direct_mod_range_hashing<>, // Probe function. quadratic_probe_fn<>, // Resize policy. hash_standard_resize_policy< hash_prime_size_policy, hash_load_check_resize_trigger<>, /* Allow external access to size. * Without setting this to true, external resizing * is not possible. */ true> >`
- `resize()`

## Control Flow
The core path uses explicit loops to insert data, iterate results, or update container state. Assertions pin postconditions after inserts, erases, policy changes, or queries. An exception path is exercised explicitly and the container is revalidated afterward to confirm failure leaves the structure usable.

## Dependencies
- `ext/pb_ds/assoc_container.hpp`
- `ext/pb_ds/hash_policy.hpp`
- `ext/pb_ds/exception.hpp`
- `cassert`

## Integration Points
This file integrates with the libstdc++ PBDS extension testsuite as both executable documentation and a regression guard for the specific policy/container combination it instantiates. The concrete tags, resize policies, or node-update hooks shown here are the main integration surface with PBDS internals.

## Risks
Because these are example-style tests, they cover a narrow scenario and often assume specific ordering, hash-policy behavior, or iterator validity rules. They are strong regression guards for the demonstrated path but not exhaustive stress tests.

## Test/Build Signals
Most files are runnable examples with plain `assert` checks and sometimes `cout` output. Some also add timeout or negative-compile directives for stress or expected-failure coverage. DejaGNU directives present include: { dg-timeout-factor 2.0 }.
