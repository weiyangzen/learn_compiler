# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_ring.c

## Purpose
`intel_ring.c` manages command ring buffers used by i915 requests. It creates ring VMAs, pins/maps/unpins rings, tracks head/tail/emit/space offsets, waits for room when appending commands, and handles wraparound padding.

## Important APIs/Data Structures
- `intel_engine_create_ring()` allocates an `intel_ring` and its GGTT VMA.
- `intel_ring_pin()`, `__intel_ring_pin()`, and `intel_ring_unpin()` manage pin count, GGTT pinning, CPU mapping, and purgeability.
- `intel_ring_reset()` resets head/tail/emit to a valid tail offset.
- `intel_ring_update_space()` recomputes available bytes.
- `intel_ring_begin()` reserves command space for an `i915_request`, waits if necessary, wraps with MI_NOOP padding, and returns a write pointer.
- `intel_ring_free()` releases the ring VMA and structure.

## Control Flow
Ring creation validates power-of-two size and hardware ring-control limits, allocates the ring, adjusts effective size for i830/i845 tail errata, and creates a preferred LMEM/stolen/internal backing object. Pinning performs the first-pin GGTT placement with offset bias, maps through iomap on non-LLC fenceable memory or coherent GEM map otherwise, makes the VMA unshrinkable, resets unused bytes, and stores `vaddr`. `intel_ring_begin()` calculates bytes plus reserved request finalization space, decides whether wrap padding is needed, waits on an earlier request if free space is insufficient, emits NOOPs over the wrap tail, poisons debug memory if enabled, advances `emit`, and subtracts ring space.

## Dependencies
The file depends on GEM object allocation/mapping, GGTT pinning, VMA lifecycle, engine and request structures, timeline request lists, GPU command definitions, and ring inline helpers from `intel_ring.h`.

## Integration Points
LRC allocation creates one ring per context. Request emitters across GT code call `intel_ring_begin()` and `intel_ring_advance()` to append GPU commands. Migration, workarounds, renderstate, perf, overlay, and submission backends all depend on the ring reservation contract.

## Risks
Ring space accounting must include reserved request finalization bytes or request completion can fail. Wraparound at zero has hardware errata, so pin bias and NOOP padding matter. Waiting for space assumes timeline request ordering can identify a target that frees enough space. Map/unmap paths must match iomap versus GEM mapping mode. Incorrect effective size or alignment can cause hardware hangs.

## Test/Build Signals
Build validates ring, VMA, and request helpers. Runtime signals include successful command emission under wrap pressure, no `-ENOSPC` from valid timelines, and stable request retirement. Conditional selftest coverage comes from `selftest_ring.c`.
