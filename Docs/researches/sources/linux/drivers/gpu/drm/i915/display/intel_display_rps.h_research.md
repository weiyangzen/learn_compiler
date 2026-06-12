# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_rps.h

## Purpose
`intel_display_rps.h` declares the display-to-parent RPS interface. It lets display update code request deferred boosts, mark interactivity, and manage ILK display RPS interrupts without exposing implementation details.

## Important APIs/data structures
The header forward-declares `struct dma_fence`, `struct drm_crtc`, `struct intel_atomic_state`, and `struct intel_display`. It declares `intel_display_rps_boost_after_vblank()`, `intel_display_rps_mark_interactive()`, `ilk_display_rps_enable()`, `ilk_display_rps_disable()`, and `ilk_display_rps_irq_handler()`.

## Control flow
The header itself has no control flow. The declared lifecycle is event-driven: display code schedules a vblank-time boost for a fence, atomic code marks interactive state as it changes, and interrupt code enables, disables, or handles ILK RPS events.

## Dependencies
The header depends only on `linux/types.h` plus opaque type declarations. It intentionally avoids requiring callers to include DMA fence or DRM CRTC implementation headers unless they need full definitions.

## Integration points
Callers include display flip, vblank, atomic commit, and interrupt paths. This header forms the public boundary between display code and the RPS implementation hidden behind parent callbacks.

## Risks
The API conveys ownership-sensitive objects: callers pass a fence and CRTC that must remain meaningful until the implementation takes its own references. Interactivity state is stored in the atomic state, so callers should use it consistently within one commit.

## Test/build signals
Compile-time signals are prototype matches with `intel_display_rps.c` and correct includes from flip/IRQ users. Runtime signals are vblank boost behavior, interactive RPS state transitions, and interrupt enable/disable balance on ILK-era hardware.
