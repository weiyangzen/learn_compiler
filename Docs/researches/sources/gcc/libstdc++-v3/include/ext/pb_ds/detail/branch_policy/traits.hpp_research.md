# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/branch_policy/traits.hpp

## Purpose
- Declares the primary trait templates that connect tree or trie node-update policies to concrete node and iterator traits.

## Important APIs/Data Structures
- Forward declarations of `tree_traits` and `trie_traits`, plus the temporary `PB_DS_DEBUG_VERIFY` macro used by included trait specializations.

## Control Flow
- The file introduces the generic trait signatures, then includes the concrete specializations for red-black trees, splay trees, ordered-vector trees, and Patricia tries.

## Dependencies
- Depends on pb_ds iterator tags, `types_traits`, and node-metadata selector infrastructure from tree and trie policy layers.
- Most of the work is type-level: extracting references, key views, and metadata shapes without imposing runtime storage.

## Integration Points
- Provides shared policy glue used by tree-like pb_ds containers and their node-update adapters.
- These traits connect container-facing policies to concrete iterator and metadata types supplied by tree and trie implementations.

## Risks
- It is a central aggregation point, so include-order mistakes or inconsistent forward declarations can break several container families at once.

## Test/Build Signals
- The important build signal is template substitution success across multiple tree and trie instantiations.
- Because runtime logic is minimal, failures usually show up as compile-time type errors or debug-assert contract mismatches in consuming containers.
