# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/ov_tree_map_/info_fn_imps.hpp
## Purpose
Provides the cheap size/capacity query functions for the ordered-vector tree.

## Important APIs/Data Structures
`size()` returns `m_size` after debug validation.
`max_size()` forwards to the static value allocator.
`empty()` derives from `size() == 0`.
The only data of interest is the scalar container state: `m_size` and the static allocator singleton.

## Control Flow
These are constant-time accessors with no structural traversal. `size()` optionally triggers validation before exposing the count; `empty()` layers on top of `size()` so debug checks flow through one place.

## Dependencies
Depends on the member fields declared in `ov_tree_map_.hpp` and on the allocator type rebound there.

## Integration Points
These accessors are the basic status API used by the rest of the container family, especially the mutation files that branch on empty or zero-size cases.

## Risks
Low algorithmic risk. The only real hazard is stale `m_size` if a mutating path forgets to update it, which would mislead both public queries and internal branch decisions.

## Test/Build Signals
Should compile into any instantiation of `ov_tree_map_.hpp`. Signals are simple: size changes match inserts/erasures, `empty()` flips exactly at zero, and `max_size()` is allocator-driven rather than container-specific.
