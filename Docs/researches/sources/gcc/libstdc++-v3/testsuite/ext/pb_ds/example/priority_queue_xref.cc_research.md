# Research: sources/gcc/libstdc++-v3/testsuite/ext/pb_ds/example/priority_queue_xref.cc

## Purpose
This example shows how to cross-reference priority queues and other containers. I.e., using an associative container to map keys to entries in a priority queue, and using the priority queue to map entries to the associative container.

## Important APIs/Data Structures
- `cc_hash_table< int, pq_t::point_iterator>`
- `__gnu_pbds::priority_queue< int>`
- `priority_queue< int>`
- `push()`
- `pop()`
- `erase()`

## Control Flow
Assertions pin postconditions after inserts, erases, policy changes, or queries. An exception path is exercised explicitly and the container is revalidated afterward to confirm failure leaves the structure usable. Printed output documents traversal order or query results, so the file doubles as runnable documentation.

## Dependencies
- `iostream`
- `cassert`
- `ext/pb_ds/priority_queue.hpp`
- `ext/pb_ds/assoc_container.hpp`

## Integration Points
This file integrates with the libstdc++ PBDS extension testsuite as both executable documentation and a regression guard for the specific policy/container combination it instantiates. The concrete tags, resize policies, or node-update hooks shown here are the main integration surface with PBDS internals.

## Risks
Because these are example-style tests, they cover a narrow scenario and often assume specific ordering, hash-policy behavior, or iterator validity rules. They are strong regression guards for the demonstrated path but not exhaustive stress tests.

## Test/Build Signals
Most files are runnable examples with plain `assert` checks and sometimes `cout` output. Some also add timeout or negative-compile directives for stress or expected-failure coverage.
