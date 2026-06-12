# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_timeline_types.h

## Purpose
`intel_timeline_types.h` defines `struct intel_timeline`, the core state object that tracks request ordering, sequence numbers, HWSP storage, active requests, dependency sync state, and lifetime for an i915 execution timeline.

## Important APIs/data structures
- `fence_context` and `seqno` identify DMA fence sequencing.
- `mutex` serializes request flow.
- `pin_count` and `active_count` separately track pinned storage and in-flight/construction activity.
- HWSP fields include `hwsp_map`, `hwsp_seqno`, `hwsp_ggtt`, `hwsp_offset`, and `has_initial_breadcrumb`.
- Request/dependency fields include `requests`, `last_request`, `active`, `retire`, and `sync`.
- Linking/lifetime fields include `link`, `engine_link`, `gt`, `kref`, and `rcu`.

## Control flow
This type file has no executable logic. The implementation initializes the fields during creation, updates counters during pin/enter/exit/unpin, uses request lists while scheduling/retiring work, and frees the object through RCU after the final kref drops.

## Dependencies
It includes Linux list, kref, mutex, RCU, types, and `i915_active_types.h`. It forward declares VMA, syncmap, and GT types.

## Integration points
The timeline is shared by request construction, breadcrumb completion tracking, active retirement, sync dependency elision, engine status-page management, and GT debug reporting. Legacy ring submission creates an engine timeline linked through `engine_link`.

## Risks
The comments document why `pin_count` and `active_count` cannot be collapsed; changing their semantics risks either unpinned HWSP memory or lost idle detection. `last_request` is RCU guarded without an owned request reference, so users must acquire a fence safely. `sync` is intentionally discarded when idle, which assumes all tracked barriers are complete.

## Test/build signals
There are no direct tests in this header. Timeline selftests in the implementation validate expected behavior around pinning, sequencing, and mock timelines.
