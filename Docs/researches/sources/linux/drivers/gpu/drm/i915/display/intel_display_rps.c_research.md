# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_rps.c

## Purpose
`intel_display_rps.c` connects display activity to parent RPS frequency management. It can boost GPU frequency after vblank if a fence has not started, mark atomic commits as interactive, and route ILK display RPS interrupts to the parent RPS handler.

## Important APIs/data structures
The exported functions are `intel_display_rps_boost_after_vblank()`, `intel_display_rps_mark_interactive()`, `ilk_display_rps_enable()`, `ilk_display_rps_disable()`, and `ilk_display_rps_irq_handler()`.

The internal `struct wait_rps_boost` embeds a `wait_queue_entry`, a `struct drm_crtc *`, and a `struct dma_fence *`. It is installed on the CRTC vblank waitqueue so the callback can decide whether to boost after the next vblank.

## Control flow
`intel_display_rps_boost_after_vblank()` checks parent RPS availability and display generation, obtains a vblank reference, allocates a wait entry, references the fence, and adds the wait entry to the CRTC vblank waitqueue. On vblank wakeup, `do_rps_boost()` calls `intel_parent_rps_boost_if_not_started()`, drops the fence and vblank references, removes the waitqueue entry, frees the wait object, and returns 1 to indicate it handled the wake.

`intel_display_rps_mark_interactive()` avoids duplicate parent notifications by comparing `state->rps_interactive` with the requested value. The ILK enable/disable helpers take `display->irq.lock` and toggle `DE_PCU_EVENT`; the IRQ handler delegates to `intel_parent_rps_ilk_irq_handler()`.

## Dependencies
This file depends on DRM vblank waitqueues, DMA fences, i915 display IRQ helpers, register definitions for `DE_PCU_EVENT`, `struct intel_atomic_state`, and parent RPS hooks from `intel_parent.h`.

## Integration points
The boost path is used by display update/flip code that wants a fence to make progress before the next vblank. The interactive marker integrates atomic state with parent RPS policy. The ILK helpers integrate display interrupt enablement with RPS event handling on older platforms.

## Risks
The vblank wait entry owns references to both the CRTC vblank and the fence; missed cleanup would leak references. The callback assumes the wait object remains valid until vblank wakeup. Adding waitqueue entries after a vblank race can delay boost until the next vblank. RPS is skipped entirely when unavailable or display version is below 6, so callers must tolerate no boost.

## Test/build signals
Build signals include availability of parent RPS hooks and IRQ helpers. Runtime signals include fence completion latency around flips, RPS frequency behavior during interactive display updates, absence of vblank ref leaks, and correct ILK PCU event interrupt handling.
