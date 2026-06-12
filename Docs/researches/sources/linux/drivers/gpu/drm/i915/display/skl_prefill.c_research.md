# Research: sources/linux/drivers/gpu/drm/i915/display/skl_prefill.c

## Purpose

`skl_prefill.c` computes scanline-prefill requirements for SKL-style display pipelines. It combines fixed framestart/translation latency, WM0 prefill, scaler prefill, DSC prefill, and CDCLK/scaler adjustment factors to decide whether vblank is long enough and what guardband or CDCLK is needed.

## Important APIs/Data Structures

- Public functions: `skl_prefill_init_worst()`, `skl_prefill_init()`, `skl_prefill_vblank_too_short()`, `skl_prefill_min_guardband()`, and `skl_prefill_min_cdclk()`.
- `struct skl_prefill_ctx` stores `.16` fixed-point scanline contributions and `.16` adjustment factors.
- Internal helpers convert microseconds to scanlines, build worst/current contexts, apply fixed-point adjustments, and compare against vblank guardband.

## Control Flow

Initialization zeroes the context, stores framestart delay, adds a hardcoded 20 usec translation-walk allowance, and pulls DSC prefill. The worst-case initializer uses worst-case watermark/scaler/CDCLK helpers; the normal initializer uses current state helpers. Prefill composition runs DSC through the second scaler adjustment, adds second-scaler lines, runs through the first scaler adjustment, adds first-scaler and WM0 lines, then applies CDCLK adjustment and fixed latency.

Query helpers add caller-supplied latency in microseconds, convert it to lines, and either return the required integer guardband, compare it against vblank length, or compute the minimum CDCLK that can fit unadjusted prefill into available guardband.

## Dependencies

The file depends on display mode timing, `intel_cdclk` prefill adjustment/minimum-CDCLK helpers, vblank length helpers, VDSC prefill helpers, scaler prefill helpers, and SKL watermark prefill/latency helpers.

## Integration Points

VRR guardband computation uses worst-case prefill to find a safe delayed-vblank point. CDCLK selection can use `skl_prefill_min_cdclk()` when existing vblank guardband is too short. Scaler, watermark, and DSC modules each contribute their portion of the prefill model.

## Risks

All calculations use `.16` fixed-point scanlines, so callers must not treat intermediate values as integer lines. `skl_prefill_min_cdclk()` subtracts fixed prefill from vblank guardband; if fixed prefill already exceeds guardband, unsigned underflow is a risk unless callers prevent that situation. The 20 usec fixed translation-walk allowance and current FIXME-heavy scaler estimates are conservative approximations rather than per-platform measured values.

## Test/Build Signals

Build verifies dependencies on CDCLK, scaler, watermark, VDSC, and vblank helpers. Runtime signals include VRR guardbands large enough to avoid underruns, CDCLK increases when prefill cannot fit, and consistent behavior when scalers, DSC, SAGV, and watermark latencies are enabled.
