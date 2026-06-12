# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dpll.h

## Purpose

`intel_dpll.h` declares the display PLL interface implemented mainly by `intel_dpll.c` and used by display modeset, encoder, and shared-DPLL manager code. It covers clock-hook initialization, CRTC clock computation, DPLL reservation, legacy divider math, hardware-state readout, VLV/CHV/BXT helper math, PLL force-enable/disable, normal PLL enable/disable, clock readout, assertions, and fuzzy clock comparison.

## Important APIs and Data Structures

This header forward-declares `struct dpll`, `struct intel_atomic_state`, `struct intel_crtc`, `struct intel_crtc_state`, `struct intel_display`, and `struct intel_dpll_hw_state`; the concrete definitions are kept in display type and DPLL manager headers.

Declared API groups:

- Modeset hooks:
  - `intel_dpll_init_clock_hook()`
  - `intel_dpll_crtc_compute_clock()`
  - `intel_dpll_crtc_get_dpll()`
- Divider and hardware-state helpers:
  - `i9xx_calc_dpll_params()`
  - `i9xx_dpll_compute_fp()`
  - `i9xx_dpll_get_hw_state()`
  - `vlv_compute_dpll()`
  - `chv_compute_dpll()`
  - `bxt_find_best_dpll()`
  - `chv_calc_dpll_params()`
- VLV/CHV force controls:
  - `vlv_force_pll_on()`
  - `vlv_force_pll_off()`
- PLL enable/disable:
  - `chv_enable_pll()` / `chv_disable_pll()`
  - `vlv_enable_pll()` / `vlv_disable_pll()`
  - `i9xx_enable_pll()` / `i9xx_disable_pll()`
- Clock readout:
  - `i9xx_crtc_clock_get()`
  - `vlv_crtc_clock_get()`
  - `chv_crtc_clock_get()`
- State checks:
  - `assert_pll_enabled()`
  - `assert_pll_disabled()`
  - `intel_dpll_clock_matches()`

## Control Flow

The header has no implementation control flow. Its declarations define the order expected by callers: initialize platform clock hooks, compute clock state for an enabled CRTC, reserve any shared DPLL when applicable, enable or disable the PLL during modeset sequencing, and read back/assert state during get-config or verification.

The VLV force-on/off API is a side path for cases where a pipe PLL must be enabled even though the pipe itself is not being enabled.

## Dependencies

The header includes `<linux/types.h>` for fixed-size integer types and relies on forward declarations for all i915 display structures. It also uses `enum pipe`, so any includer must have a compatible declaration in scope or rely on this header’s forward declaration.

## Integration Points

`intel_dpll.c` implements all declarations in this header. `intel_dpll_mgr.c` uses `bxt_find_best_dpll()` and `chv_calc_dpll_params()` for BXT/GLK port PLL programming. Atomic modeset code uses the compute/get hooks. Encoder and CRTC enable/disable code uses platform-specific PLL enable/disable and assertion helpers. Display get-config paths use the CRTC clock readout functions to reconstruct `port_clock` from hardware.

## Risks

- This header mixes legacy per-pipe PLL APIs with shared-DPLL delegation entry points; callers must know which platform path they are on.
- `struct dpll` and `struct intel_dpll_hw_state` are opaque here, so ABI changes in their definitions require synchronized implementation and caller updates.
- The exported BXT helper uses CHV-style fixed-point divider math under the hood, so changes to declaration semantics would affect both legacy and shared-DPLL code.

## Test and Build Signals

Header regressions show up as compile failures in display modeset, DPLL manager, and encoder code. Runtime validation belongs to `intel_dpll.c` and `intel_dpll_mgr.c`: clock computation success, PLL lock, readout consistency, and atomic state verification. Useful build coverage includes configurations with legacy i9xx/VLV/CHV code and newer shared-DPLL platforms that still include this interface.
