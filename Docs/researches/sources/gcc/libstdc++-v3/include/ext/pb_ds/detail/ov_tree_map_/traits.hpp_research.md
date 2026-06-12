# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/ov_tree_map_/traits.hpp
## Purpose
Specializes PBDS `tree_traits` for `ov_tree_tag`, binding the ordered-vector tree to its node-iterator types, metadata type, and node-update policy plumbing.

## Important APIs/Data Structures
The specialization computes `value_type` through `types_traits`.
`metadata_type` is selected through `tree_node_metadata_dispatch`.
`node_const_iterator` and `node_iterator` are aliases to the implicit-tree iterators from `node_iterators.hpp`.
`node_update` instantiates the user-supplied policy template with those iterator types.
`null_node_update_pointer` provides the dispatch handle used to compile out metadata work when no policy is active.
There is a separate set specialization where mutable node iteration collapses to const iteration.

## Control Flow
This is compile-time trait wiring rather than runtime control flow. Template specialization chooses map versus set behavior and real-policy versus null-policy paths before any container instance exists.

## Dependencies
Depends on `node_iterators.hpp`, `types_traits`, and PBDS metadata dispatch helpers declared elsewhere in the library.

## Integration Points
Consumed directly by `ov_tree_map_.hpp` as its `Node_And_It_Traits` argument. The rest of the container family relies on these aliases for policy invocation, metadata storage typing, and node iterator exposure.

## Risks
Mostly compile-time coupling risk. If iterator signatures or metadata dispatch contracts change elsewhere, this specialization must change in lockstep. The set specialization also deliberately suppresses mutable node iteration, which policy authors must respect.

## Test/Build Signals
Signals are successful instantiation of both map and set forms, with and without node-update policies. Breakage typically appears as template substitution errors rather than runtime faults.
