# Research: sources/linux/drivers/gpu/drm/i915/display/intel_fdi.c

## Purpose
Implements FDI (Flexible Display Interface) configuration and link training for platforms where the CPU display pipe sends pixels to PCH display outputs. It computes required lanes, checks shared bandwidth constraints, controls PLLs, trains ILK/SNB/IVB/HSW links, and exposes state assertions.

## Important APIs/Data Structures
- `struct intel_fdi_funcs` provides a platform-selected `fdi_link_train()` hook.
- Public APIs include FDI assertions, `intel_fdi_link_train()`, `intel_fdi_add_affected_crtcs()`, `intel_fdi_pll_freq_update()`, `intel_fdi_link_freq()`, `ilk_fdi_compute_config()`, `intel_fdi_atomic_check_link()`, `intel_fdi_normal_train()`, HSW link train/disable, ILK PLL enable/disable, ILK disable, and `intel_fdi_init_hook()`.
- Uses `crtc_state->fdi_lanes`, `crtc_state->fdi_m_n`, `pipe_bpp`, `port_clock`, `display->fdi.pll_freq`, and `display->funcs.fdi`.

## Control Flow
Atomic compute derives lane count from adjusted pixel clock, link frequency, and bpp, then computes M/N values. Atomic link check validates lane usage, including Ivy Bridge shared pipe B/C restrictions; when possible it reduces bpp and returns `-EAGAIN` to trigger recompute. Runtime training selects ILK, SNB, or IVB manual routines through the hook, while HSW uses DDI E in FDI mode with DP training registers. Disable paths unwind TX/RX enable, PLL, PCD clock, and training pattern state in platform-specific order.

## Dependencies
Uses DRM fixed-point helpers, i915 atomic helpers, CRTC/encoder state, DDI and DP training helpers, link bandwidth reduction, MMIO accessors, display register definitions, and FDI register macros.

## Integration Points
Used by modeset compute/check paths for PCH encoders, by enable/disable sequences for FDI outputs, by state checkers, and by platform init to install the appropriate training function table.

## Risks
FDI programming is timing-sensitive: register ordering, posting reads, and microsecond delays are required. Ivy Bridge pipe B/C bifurcation can require modesetting an otherwise unchanged pipe. HSW DDI-FDI mode shares resources with DDI A/E and SPLL. Returning the wrong error from bandwidth checks can either block valid modes or miss required recomputation.

## Test/Build Signals
Build checks register and helper availability. Runtime signals are FDI train success/failure logs, state assertion warnings, successful PCH-connected display modes, bpp fallback behavior under bandwidth pressure, and correct disable without lingering PLL/TX/RX state.
