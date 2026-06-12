# Research: sources/linux/drivers/gpu/drm/i915/display/intel_modeset_verify.c

## Purpose
This file cross-checks software atomic modeset state against live hardware state after modeset/fastset operations and when disabling resources. It is a diagnostic correctness layer for CRTCs, connectors, encoders, DPLLs, MPLLB, and watermarks.

## Important APIs/Data Structures
Public entry points are `intel_modeset_verify_crtc()` and `intel_modeset_verify_disabled()`. Key helpers are `intel_connector_verify_state()`, `verify_connector_state()`, `verify_encoder_state()`, `verify_crtc_state()`, and `intel_pipe_config_sanity_check()`. It compares `struct intel_atomic_state`, `struct intel_crtc_state`, `struct intel_encoder`, and `struct drm_connector_state`.

## Control Flow
For a CRTC that needs a modeset or fastset, verification first checks watermark state, then connector state, then allocates a temporary CRTC state and rereads the pipe config from hardware. It compares active bits, transitional CRTC activity, encoder pipe assignment, FDI-derived dotclock, and full pipe configuration. Disabled verification scans encoders/connectors and asks DPLL code to confirm unused PLLs are off.

## Dependencies
The file depends on DRM atomic state helpers, Intel pipe config readout/comparison, encoder `get_hw_state()` hooks, FDI link frequency calculation, CRTC state dump, DPLL/MPLLB verification, and watermark verification.

## Integration Points
It is called from atomic commit paths after hardware programming. Its warnings are intended to catch mismatches between software state tracking and register state before they cause later commits to inherit bad assumptions.

## Risks
Verification reads live hardware and may expose platform-specific false positives if readout hooks are incomplete. Joiner primary handling, MST encoder special cases, and FDI rounding tolerances are sensitive. Temporary state allocation failures silently skip deeper CRTC comparison.

## Test/Build Signals
Runtime evidence is `INTEL_DISPLAY_STATE_WARN()` output, plus CRTC state dumps when pipe config comparison fails. Useful tests are modeset, fastset, disable, MST, FDI/PCH, and watermark-heavy display scenarios.
