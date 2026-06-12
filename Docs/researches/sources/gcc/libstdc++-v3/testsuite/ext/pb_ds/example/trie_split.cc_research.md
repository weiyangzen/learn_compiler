# Research: sources/gcc/libstdc++-v3/testsuite/ext/pb_ds/example/trie_split.cc

## Purpose
This example shows how to split trie based containers, i.e., the opposite of a join operation.

## Important APIs/Data Structures
- `trie<string, char>`
- `split()`

## Control Flow
The core path uses explicit loops to insert data, iterate results, or update container state. Assertions pin postconditions after inserts, erases, policy changes, or queries.

## Dependencies
- `string`
- `cassert`
- `ext/pb_ds/assoc_container.hpp`

## Integration Points
This file integrates with the libstdc++ PBDS extension testsuite as both executable documentation and a regression guard for the specific policy/container combination it instantiates. The concrete tags, resize policies, or node-update hooks shown here are the main integration surface with PBDS internals.

## Risks
Because these are example-style tests, they cover a narrow scenario and often assume specific ordering, hash-policy behavior, or iterator validity rules. They are strong regression guards for the demonstrated path but not exhaustive stress tests.

## Test/Build Signals
Most files are runnable examples with plain `assert` checks and sometimes `cout` output. Some also add timeout or negative-compile directives for stress or expected-failure coverage.
