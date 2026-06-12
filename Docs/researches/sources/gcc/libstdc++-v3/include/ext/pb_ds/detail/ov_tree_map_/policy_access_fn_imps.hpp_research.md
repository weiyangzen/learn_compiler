# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/ov_tree_map_/policy_access_fn_imps.hpp
## Purpose
Exposes the comparator object embedded in the ordered-vector tree.

## Important APIs/Data Structures
`get_cmp_fn()` and its const overload simply return `*this` because the container inherits from `Cmp_Fn`.
No extra data structures are introduced beyond the comparator base subobject.

## Control Flow
These are trivial accessors with no branching or allocation. The important design point is that policy access is implemented through inheritance, not through a named member field.

## Dependencies
Depends on the comparator base being a direct public base of the container in `ov_tree_map_.hpp`.

## Integration Points
Used by callers that need the exact comparator instance configured for the container. It also documents the broader PBDS pattern of exposing policy objects by returning base-class references.

## Risks
Low risk. The main coupling is that any future change from inheritance to composition would require this file to change.

## Test/Build Signals
Compiles in any instantiation. A useful signal is that comparator state survives copy/swap and is observable consistently through these accessors.
