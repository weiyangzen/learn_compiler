# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_buffer_pool.h

## Purpose
This header exposes the GT buffer pool interface and small active-tracking helpers for users that borrow pooled internal GEM buffers.

## Important APIs/data structures
It declares `intel_gt_get_buffer_pool`, `intel_gt_buffer_pool_mark_used`, `intel_gt_init_buffer_pool`, `intel_gt_flush_buffer_pool`, and `intel_gt_fini_buffer_pool`. Inline helpers are `intel_gt_buffer_pool_mark_active()` and `intel_gt_buffer_pool_put()`, both operating on `struct intel_gt_buffer_pool_node`.

## Control flow
Callers get a node, mark it used once they hold the object and need pinned pages, associate the node lifetime with an `i915_request` via `intel_gt_buffer_pool_mark_active()`, then release the active reference with `intel_gt_buffer_pool_put()`. Retirement is implemented in the C file through `i915_active`.

## Dependencies
The header includes `i915_active.h` and `intel_gt_buffer_pool_types.h`, and forward-declares `struct intel_gt` and `struct i915_request`.

## Integration points
It is included by GT core initialization and by any command parser or batch-shadowing code that needs temporary buffers. The inline active helper links pool nodes to request completion.

## Risks
`intel_gt_buffer_pool_mark_active()` warns if the node was not pinned via `mark_used()`. Callers must preserve the get/mark/active/put ordering or the pool can return objects to the cache too early.

## Test/build signals
Compile coverage validates inlines against `i915_active` signatures. Runtime signals are warning-free request completion and clean final pool teardown.
