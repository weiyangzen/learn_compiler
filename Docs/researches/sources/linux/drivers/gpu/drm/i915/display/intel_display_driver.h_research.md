# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_driver.h

## Purpose
This header declares the high-level display driver lifecycle and access-control interface used by parent driver code and display reset code.

## Important APIs/Data Structures
- Probe/lifecycle declarations: probe defer, hardware init, early probe, staged probe, registration, removal, unregister, suspend, and resume.
- Reset integration: `__intel_display_driver_resume()`.
- Access-control API: enable, disable, suspend, resume, and check display hardware access.
- Forward declarations for `drm_atomic_state`, `drm_modeset_acquire_ctx`, `intel_display`, and `pci_dev`.

## Control Flow
The header describes the expected staged order by grouping functions: probe before/after IRQ and GEM, registration after probe, removal before/after IRQ and GEM teardown, and suspend/resume state handling. Actual control flow is implemented in `intel_display_driver.c`.

## Dependencies
- `<linux/types.h>` for `bool`.
- DRM and Intel display types are forward-declared to avoid unnecessary includes.

## Integration Points
- Included by the parent driver, reset handling, and display lifecycle code.
- Provides the interface boundary between top-level device management and low-level display subsystem modules.

## Risks
- Callers must respect lifecycle stage boundaries; the type signatures alone do not enforce correct ordering.
- `__intel_display_driver_resume()` is intentionally exposed for reset code and should not become a general resume bypass.
- Access-control functions must remain synchronized with the semantics documented in the implementation.

## Test/Build Signals
- Build coverage validates caller/implementation signature parity.
- Lifecycle integration is tested through driver probe/remove, runtime/system suspend-resume, and display reset flows.
