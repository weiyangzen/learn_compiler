# Research: sources/linux/drivers/gpu/drm/i915/display/intel_fdi.h

## Purpose
Declares the internal display-driver interface for FDI bandwidth computation, link training, PLL control, disable, and hardware state assertions.

## Important APIs/Data Structures
- Declares compute/check functions: `ilk_fdi_compute_config()`, `intel_fdi_atomic_check_link()`, `intel_fdi_add_affected_crtcs()`, and `intel_fdi_link_freq()`.
- Declares runtime programming functions: `intel_fdi_link_train()`, `intel_fdi_normal_train()`, `ilk_fdi_pll_enable()`, `ilk_fdi_pll_disable()`, `ilk_fdi_disable()`, `hsw_fdi_link_train()`, `hsw_fdi_disable()`, and `intel_fdi_pll_freq_update()`.
- Declares assertion helpers for TX/RX and PLL enabled/disabled states.

## Control Flow
The header imposes the expected modeset sequence: compute lanes and M/N, check shared link constraints, enable PLLs, train the link, switch to normal training, and disable in reverse during teardown. Assertions are available to validate state around those transitions.

## Dependencies
Depends on Linux types and forward declarations for pipe, atomic state, CRTC state, display, encoder, and bandwidth limits.

## Integration Points
Included by modeset compute/check, PCH encoder enable/disable, display init hooks, and state verification code.

## Risks
Because FDI support is limited to older and PCH/HSW paths, configuration-specific build coverage is important. The duplicated `struct intel_display;` forward declaration is harmless but indicates this header is hand-maintained.

## Test/Build Signals
Compile coverage catches signature drift. Runtime signals are FDI modes on ILK/SNB/IVB/HSW, assertion warnings, and bandwidth fallback tests.
