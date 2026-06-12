# Research: sources/linux/drivers/gpu/drm/xe/xe_ggtt_types.h

## Purpose
`xe_ggtt_types.h` provides forward declarations and callback type aliases for GGTT node transformations and PTE writes.

## Important APIs/data structures
It forward-declares `struct xe_ggtt` and `struct xe_ggtt_node`. `xe_ggtt_set_pte_fn` is the callback signature for writing a PTE. `xe_ggtt_transform_cb` is the signature for custom mapping transforms that populate a node using PTE flags and a set-PTE callback.

## Control flow
No runtime control flow exists here. The callback types allow implementation code to call display or other transform functions while keeping the GGTT core generic.

## Dependencies
It includes Linux types and DRM `drm_mm` because GGTT nodes are backed by DRM memory-manager allocations in the implementation.

## Integration points
`xe_ggtt_insert_node_transform()` accepts `xe_ggtt_transform_cb`, allowing callers such as display to build non-linear or rotated mappings.

## Risks
Transform callbacks run while the GGTT lock is held in the implementation, so callbacks must not sleep unexpectedly or re-enter GGTT locking in unsafe ways. They must only write within the allocated node.

## Test/build signals
Build coverage validates callback signatures between GGTT and transform providers. Runtime coverage comes from transformed GGTT mappings and PTE correctness.
