# Research: sources/linux/drivers/gpu/drm/i915/display/hsw_ips.h

## Purpose
This header declares the Haswell/Broadwell IPS management interface used by the i915 atomic display pipeline. It also provides inert stubs for non-i915 builds.

## Important APIs and Data Structures
- `hsw_ips_disable()`, `hsw_ips_pre_update()`, and `hsw_ips_post_update()` sequence IPS around display updates.
- `hsw_crtc_supports_ips()` exposes platform/pipe capability.
- `hsw_ips_min_cdclk()` and `hsw_ips_compute_config()` integrate IPS with clock and state computation.
- `hsw_ips_get_config()` supports hardware state readout.
- `hsw_ips_crtc_debugfs_add()` registers debugfs controls.
- The header forward-declares `struct intel_atomic_state`, `struct intel_crtc`, and `struct intel_crtc_state`.

## Control Flow
- With `I915` defined, declarations bind callers to the implementations in `hsw_ips.c`.
- Without `I915`, inline stubs return false or zero and perform no actions, leaving callers buildable without IPS support.

## Dependencies
- Includes `<linux/types.h>` for `bool`.
- Avoids full display headers by using forward declarations.

## Integration Points
- Atomic modeset and CRTC setup code use this header to compute, read, and sequence IPS state.
- Debugfs setup calls through this header without needing the implementation details.
- CDCLK calculation can query IPS requirements through `hsw_ips_min_cdclk()`.

## Risks
- Stubbed implementations disable all IPS behavior outside i915 builds, which is only safe when no real display programming is expected.
- Header/source synchronization is required for atomic-state function signatures.
- Callers must respect the boolean return from update/disable helpers because it communicates vblank-wait requirements.

## Test and Build Signals
- Compile with `I915` validates linkage to `hsw_ips.c`.
- Compile without `I915` validates stub fallback behavior.
- No runtime signal is produced by the header itself.
