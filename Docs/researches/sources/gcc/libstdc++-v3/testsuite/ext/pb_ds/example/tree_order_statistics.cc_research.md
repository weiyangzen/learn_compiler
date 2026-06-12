# Research: sources/gcc/libstdc++-v3/testsuite/ext/pb_ds/example/tree_order_statistics.cc

## Purpose
In some cases tree structure can be used for various purposes asides from storing entries by key order. This example shows how a tree-based container can be used for order-statistics, i.e., for determining the order of each key in the (ordered) sequence of keys stored within the container object.

## Important APIs/Data Structures
- `tree< int, null_type, less<int>, rb_tree_tag, // This policy updates nodes' metadata for order statistics. tree_order_statistics_node_update>`
- `order_of_key()`
- `find_by_order()`

## Control Flow
Assertions pin postconditions after inserts, erases, policy changes, or queries.

## Dependencies
- `cassert`
- `ext/pb_ds/assoc_container.hpp`
- `ext/pb_ds/tree_policy.hpp`

## Integration Points
This file integrates with the libstdc++ PBDS extension testsuite as both executable documentation and a regression guard for the specific policy/container combination it instantiates. The concrete tags, resize policies, or node-update hooks shown here are the main integration surface with PBDS internals.

## Risks
Because these are example-style tests, they cover a narrow scenario and often assume specific ordering, hash-policy behavior, or iterator validity rules. They are strong regression guards for the demonstrated path but not exhaustive stress tests.

## Test/Build Signals
Most files are runnable examples with plain `assert` checks and sometimes `cout` output. Some also add timeout or negative-compile directives for stress or expected-failure coverage.
