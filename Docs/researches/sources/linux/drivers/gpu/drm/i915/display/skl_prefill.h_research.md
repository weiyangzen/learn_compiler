# Research: sources/linux/drivers/gpu/drm/i915/display/skl_prefill.h

## Purpose

`skl_prefill.h` declares the SKL prefill calculation API and the context structure used to store prefill components and adjustment factors.

## Important APIs/Data Structures

- `struct skl_prefill_ctx` contains `.16` scanline prefill fields: fixed, WM0, first scaler, second scaler, DSC, and full.
- The same context contains `.16` adjustment factors for CDCLK, first scaler, and second scaler.
- `skl_prefill_init_worst()` builds a conservative context.
- `skl_prefill_init()` builds a context from current atomic state.
- `skl_prefill_vblank_too_short()`, `skl_prefill_min_guardband()`, and `skl_prefill_min_cdclk()` query guardband/CDCLK constraints.

## Control Flow

The header has no implementation flow. It defines a two-step usage pattern: initialize a context from a CRTC state, then ask whether a latency budget fits in vblank or what guardband/CDCLK is required.

## Dependencies

It depends only on Linux integer/boolean types and a forward declaration of `struct intel_crtc_state`. Implementation-side dependencies are hidden from callers.

## Integration Points

VRR guardband code, CDCLK calculation, and watermark/scaler/DSC timing logic use this API to share one prefill model. The explicit context object lets callers initialize once and issue multiple guardband/CDCLK queries.

## Risks

The units are encoded in comments rather than types. Misinterpreting `.16` fixed-point fields as whole scanlines will produce guardbands that are too large or too small. Callers must choose between worst-case and current-state initialization deliberately.

## Test/Build Signals

Build should verify declarations match `skl_prefill.c`. Runtime signals include sensible guardband values when latency is varied, larger worst-case values than normal-state values when scalers/CDCLK limits are active, and no underruns in VRR delayed-vblank modes.
