# Research: sources/gcc/libstdc++-v3/testsuite/ext/pb_ds/example/hash_initial_size.cc

## Purpose
This example shows how to set the initial size of a hash-based container object through its resize-policy object.

## Important APIs/Data Structures
- `gp_hash_table< int, char, int_hash, equal_to< int>, // Combining function. direct_mask_range_hashing<>, // Probe function. linear_probe_fn<>, // Resize policy. resize_policy_t>`

## Control Flow
Assertions pin postconditions after inserts, erases, policy changes, or queries.

## Dependencies
- `cassert`
- `ext/pb_ds/assoc_container.hpp`
- `ext/pb_ds/hash_policy.hpp`

## Integration Points
This file integrates with the libstdc++ PBDS extension testsuite as both executable documentation and a regression guard for the specific policy/container combination it instantiates. The concrete tags, resize policies, or node-update hooks shown here are the main integration surface with PBDS internals.

## Risks
Because these are example-style tests, they cover a narrow scenario and often assume specific ordering, hash-policy behavior, or iterator validity rules. They are strong regression guards for the demonstrated path but not exhaustive stress tests.

## Test/Build Signals
Most files are runnable examples with plain `assert` checks and sometimes `cout` output. Some also add timeout or negative-compile directives for stress or expected-failure coverage.
