# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_reset.h

## Purpose
`intel_display_reset.h` declares the public display-reset interface used by reset orchestration code. It separates the prepare and finish phases so callers can hold display modeset state across a hardware reset.

## Important APIs/data structures
The header forward-declares `struct intel_display` and defines `typedef void modeset_stuck_fn(void *context)`. It declares `intel_display_reset_test()`, `intel_display_reset_prepare()`, and `intel_display_reset_finish()`.

`intel_display_reset_prepare()` returns whether finish must be called. `intel_display_reset_finish()` accepts a `test_only` flag so callers can distinguish a forced modeset restore test from a real hardware-reset recovery.

## Control flow
The header has no executable flow, but it encodes the lifecycle contract: call prepare before reset, perform reset externally, then call finish if prepare returned true. The stuck-modeset callback is supplied by the caller and may be invoked during prepare.

## Dependencies
The header depends only on `linux/types.h` and the opaque `struct intel_display`. This keeps reset callers from needing full display type definitions just to invoke the reset lifecycle.

## Integration points
It is consumed by the display reset implementation and by higher-level GPU reset code. The callback type links display reset preparation to engine or parent-device wedging logic when framebuffer pinning may block modeset progress.

## Risks
The API relies on callers respecting the prepare/finish pairing. Forgetting finish after a true prepare return can leave modeset locks and `mode_config.mutex` held. Calling finish without a successful prepare is tolerated by the implementation but indicates lifecycle confusion.

## Test/build signals
Build signals are prototype consistency and successful inclusion from reset callers. Runtime validation comes from reset recovery tests, forced reset modeset testing, and lockdep checking for balanced modeset lock acquisition and release.
