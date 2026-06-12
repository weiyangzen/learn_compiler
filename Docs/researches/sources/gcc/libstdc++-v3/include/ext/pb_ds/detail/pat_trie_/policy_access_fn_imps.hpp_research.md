# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/pat_trie_/policy_access_fn_imps.hpp
## Purpose
Exposes the Patricia trie’s embedded access-traits object and node-update policy object.

## Important APIs/Data Structures
`get_access_traits()` returns the inherited `access_traits` base.
`get_node_update()` returns the inherited `node_update` base.
The design relies on multiple inheritance rather than named member fields.

## Control Flow
All four overloads are constant-time reference accessors with no branching.

## Dependencies
Depends on `pat_trie_.hpp` making both `access_traits` and `node_update` public base subobjects.

## Integration Points
Allows callers and higher-level adapters to retrieve the exact policy/access objects configured in the trie instance. It mirrors the policy exposure pattern used across PBDS containers.

## Risks
Low direct risk, but tightly coupled to the inheritance-based object layout.

## Test/Build Signals
Signals are that custom access traits and custom node-update policies remain observable after construction, copy, and swap.
