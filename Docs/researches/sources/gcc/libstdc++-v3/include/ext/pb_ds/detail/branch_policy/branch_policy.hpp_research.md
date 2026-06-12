# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/branch_policy/branch_policy.hpp

## Purpose
- Defines the common base policy interface used by branch-structured containers to talk in terms of iterators, extracted keys, and end sentinels.

## Important APIs/Data Structures
- Primary and const-iterator specializations of `branch_policy`, `extract_key`, `end`, and `end_iterator`.
- Important data are type aliases derived from node iterators, value types, and allocator rebound references.

## Control Flow
- The primary template assumes map-like values and extracts keys from `first`, while the const-iterator specialization treats the whole value as the key for set-like structures.

## Dependencies
- Depends on pb_ds iterator tags, `types_traits`, and node-metadata selector infrastructure from tree and trie policy layers.
- Most of the work is type-level: extracting references, key views, and metadata shapes without imposing runtime storage.

## Integration Points
- Provides shared policy glue used by tree-like pb_ds containers and their node-update adapters.
- These traits connect container-facing policies to concrete iterator and metadata types supplied by tree and trie implementations.

## Risks
- These templates sit at a policy boundary, so a wrong `value_type` or iterator-trait assumption produces confusing template errors far away from the source change.

## Test/Build Signals
- The important build signal is template substitution success across multiple tree and trie instantiations.
- Because runtime logic is minimal, failures usually show up as compile-time type errors or debug-assert contract mismatches in consuming containers.
