# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/branch_policy/null_node_metadata.hpp

## Purpose
- Provides a dummy node-metadata iterator type for structures that do not maintain real node metadata.

## Important APIs/Data Structures
- `dumnode_const_iterator` and its `value_type`, `reference`, and `const_reference` aliases.

## Control Flow
- The type simply reuses pointer aliases from `types_traits` so metadata-aware templates can still compile against a minimal placeholder.

## Dependencies
- Depends on pb_ds iterator tags, `types_traits`, and node-metadata selector infrastructure from tree and trie policy layers.
- Most of the work is type-level: extracting references, key views, and metadata shapes without imposing runtime storage.

## Integration Points
- Provides shared policy glue used by tree-like pb_ds containers and their node-update adapters.
- These traits connect container-facing policies to concrete iterator and metadata types supplied by tree and trie implementations.

## Risks
- This header intentionally does almost nothing at runtime, so the risk is semantic: code may appear metadata-capable while actually operating with a no-op placeholder.

## Test/Build Signals
- The important build signal is template substitution success across multiple tree and trie instantiations.
- Because runtime logic is minimal, failures usually show up as compile-time type errors or debug-assert contract mismatches in consuming containers.
