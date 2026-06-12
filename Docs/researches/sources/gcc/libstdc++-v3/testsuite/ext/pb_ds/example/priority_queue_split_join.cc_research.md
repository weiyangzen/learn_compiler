# Research: sources/gcc/libstdc++-v3/testsuite/ext/pb_ds/example/priority_queue_split_join.cc

## Purpose
This example shows how to split and join priority queues.

## Important APIs/Data Structures
- `__gnu_pbds::priority_queue<int>`
- `priority_queue<int>`
- `join()`
- `split()`

## Control Flow
The core path uses explicit loops to insert data, iterate results, or update container state. Assertions pin postconditions after inserts, erases, policy changes, or queries. Printed output documents traversal order or query results, so the file doubles as runnable documentation.

## Dependencies
- `functional`
- `iostream`
- `cassert`
- `ext/pb_ds/priority_queue.hpp`

## Integration Points
This file integrates with the libstdc++ PBDS extension testsuite as both executable documentation and a regression guard for the specific policy/container combination it instantiates. The concrete tags, resize policies, or node-update hooks shown here are the main integration surface with PBDS internals.

## Risks
Because these are example-style tests, they cover a narrow scenario and often assume specific ordering, hash-policy behavior, or iterator validity rules. They are strong regression guards for the demonstrated path but not exhaustive stress tests.

## Test/Build Signals
Most files are runnable examples with plain `assert` checks and sometimes `cout` output. Some also add timeout or negative-compile directives for stress or expected-failure coverage. DejaGNU directives present include: { dg-add-options using-deprecated }.
