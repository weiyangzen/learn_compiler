# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dbuf_bw.h

## Purpose
This header declares the i915 DBUF bandwidth global-state API. It lets atomic check, CDCLK, modeset readout, and CRTC disable paths access and maintain the DBUF bandwidth model without exposing the private state layout.

## Important APIs and Data Structures
- `struct intel_dbuf_bw_state` is forward-declared as the opaque global state type.
- State accessors are `to_intel_dbuf_bw_state()`, `intel_atomic_get_old_dbuf_bw_state()`, `intel_atomic_get_new_dbuf_bw_state()`, and `intel_atomic_get_dbuf_bw_state()`.
- Lifecycle and calculation APIs are `intel_dbuf_bw_init()`, `intel_dbuf_bw_calc_min_cdclk()`, `intel_dbuf_bw_min_cdclk()`, `intel_dbuf_bw_update_hw_state()`, and `intel_dbuf_bw_crtc_disable_noatomic()`.
- Forward-declared collaborators include `struct intel_atomic_state`, `struct intel_crtc`, `struct intel_display`, and `struct intel_global_state`.

## Control Flow
- This file has no runtime control flow.
- Atomic code requests old/new/current DBUF bandwidth global state, calculates minimum CDCLK from that state, and updates or clears it through the declared functions.

## Dependencies
- Includes `<drm/drm_atomic.h>`, primarily for atomic-state-related declarations used by the API surface.
- Implementation depends on i915 global state, DBUF slice iteration, watermark/DDB state, and CDCLK update helpers.

## Integration Points
- Atomic modeset code uses this header to include DBUF bandwidth in state validation and CDCLK decisions.
- Display initialization uses `intel_dbuf_bw_init()` to register the global object.
- Hardware-state synchronization and non-atomic disable paths use update/clear declarations.

## Risks
- The state type is opaque here, so consumers must not assume its layout and should use the declared helpers.
- `intel_dbuf_bw_min_cdclk()` accepts a const state pointer; callers must pass a valid initialized DBUF BW state.
- Header/API drift against `intel_dbuf_bw.c` would break CDCLK and modeset integration at build time.

## Test and Build Signals
- Build signal is clean inclusion in atomic/CDCLK/display setup code with all prototypes resolved.
- Link signal is that all declarations are implemented by `intel_dbuf_bw.c`.
- Runtime validation is covered by DBUF bandwidth atomic checks, CDCLK recalculation triggers, and readout/noatomic disable state updates.
