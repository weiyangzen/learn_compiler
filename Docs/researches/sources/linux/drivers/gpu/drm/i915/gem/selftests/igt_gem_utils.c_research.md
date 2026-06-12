# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/igt_gem_utils.c

## Purpose
This helper file provides common GEM selftest utilities for allocating requests and emitting GPU batches that store a dword pattern into a pinned VMA.

## Important APIs/Data Structures
The exported helpers are `igt_request_alloc()`, `igt_emit_store_dw()`, and `igt_gpu_fill_dw()`. `igt_emit_store_dw()` creates an internal GEM object containing MI store-dword commands and returns a pinned batch VMA. `igt_gpu_fill_dw()` creates a request on an `intel_context`, marks the batch and target VMA active, emits `emit_bb_start()`, submits the request, and releases the batch.

## Control Flow
Request allocation first resolves a context engine and creates a request after context pinning. Store batch emission calculates batch size from the target page count, writes generation-specific MI store commands for Gen8+, Gen4-7, or older hardware, flushes the CPU map, and pins the batch in the target VM. GPU fill then submits that batch and uses secure dispatch on Gen5 and earlier.

## Dependencies
The file depends on GEM context, internal object creation, GEM PM/chipset flushing, intel context/request APIs, GPU command macros, VMA pinning, and the inline `igt_vma_move_to_active_unlocked()` helper from the matching header.

## Integration Points
These helpers are used by GEM selftests that need deterministic GPU writes without duplicating batch setup. They integrate with VM offsets, request active tracking, and engine batch-start callbacks.

## Risks
The MI command encoding is generation-specific and assumes the target VMA is pinned and store-dword capable. Incorrect offset/count calculations can trigger the `GEM_BUG_ON()` bounds check. Request errors are captured by setting the request error before submission.

## Test/Build Signals
Build signals are successful resolution of request/context/VMA APIs and MI command constants. Runtime pass signals are successful batch VMA creation, request submission, and later data checks in caller tests observing the requested dword pattern.
