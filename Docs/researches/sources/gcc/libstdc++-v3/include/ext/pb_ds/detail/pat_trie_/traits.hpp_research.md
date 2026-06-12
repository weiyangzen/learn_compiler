# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/pat_trie_/traits.hpp
## Purpose
Specializes PBDS trie traits for `pat_trie_tag`, binding Patricia tries to their concrete node types, iterators, synthesized access traits, and node-update policy types.

## Important APIs/Data Structures
Computes `metadata_type` through `trie_node_metadata_dispatch`.
Defines `metadata`, `access_traits`, and `synth_access_traits` aliases.
Binds `node`, `head`, `leaf`, and `inode` to concrete `pat_trie_base` templates.
Defines forward/reverse iterators plus node iterators.
Instantiates `node_update` and `null_node_update_pointer` with the resulting types.
The set specialization collapses mutable iterators into const iterators.

## Control Flow
This is compile-time specialization only. It decides the concrete Patricia trie type graph before any runtime object exists.

## Dependencies
Depends on `pat_trie_base.hpp`, `synth_access_traits.hpp`, `types_traits`, and PBDS metadata-dispatch templates declared elsewhere in the library.

## Integration Points
Consumed directly by `pat_trie_.hpp` via its `Node_And_It_Traits` parameter. All active Patricia trie implementation files rely on the aliases formed here for node ownership, iterator exposure, and policy invocation.

## Risks
Primarily template-coupling risk. Iterator or node-signature changes in `pat_trie_base.hpp` must be mirrored here. The dual map/set specializations also need to remain behaviorally aligned except for mutability differences.

## Test/Build Signals
Signals are successful instantiation for map and set forms and correct node-update typing with and without metadata-producing policies.
