# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dpll.c

## Purpose

`intel_dpll.c` implements legacy and platform-specific display PLL clock computation, hardware-state construction, readout, enable/disable, and assertion helpers for Intel display generations before and alongside the shared DPLL manager. It covers i8xx/i9xx/G4x/Pineview/Ironlake/Sandybridge/VLV/CHV and delegates newer shared-DPLL platforms to `intel_dpll_mgr.c` through `intel_dpll_compute()` and `intel_dpll_reserve()`.

The central job is to turn a requested `crtc_state->port_clock` and output type into divider values and register images, then program those registers in the correct hardware order.

## Important APIs and Data Structures

- `struct intel_dpll_global_funcs`: per-platform hooks for CRTC clock computation and DPLL reservation.
- `struct intel_limit`: per-platform constraints for dot clock, VCO, N/M/P dividers, and P2 choices.
- Static limit tables: `intel_limits_i8xx_*`, `intel_limits_i9xx_*`, `intel_limits_g4x_*`, `pnv_limits_*`, `ilk_limits_*`, `intel_limits_vlv`, `intel_limits_chv`, and `intel_limits_bxt`.
- Divider calculators:
  - `i9xx_calc_dpll_params()`
  - `chv_calc_dpll_params()`
  - local `pnv_calc_dpll_params()` and `vlv_calc_dpll_params()`
- Hardware readout:
  - `i9xx_dpll_get_hw_state()`
  - `i9xx_crtc_clock_get()`
  - `vlv_crtc_clock_get()`
  - `chv_crtc_clock_get()`
- Clock search helpers:
  - `i9xx_find_best_dpll()`
  - `pnv_find_best_dpll()`
  - `g4x_find_best_dpll()`
  - `vlv_find_best_dpll()`
  - `chv_find_best_dpll()`
  - exported `bxt_find_best_dpll()`
- Register image builders:
  - `i9xx_dpll_compute_fp()`
  - `i9xx_compute_dpll()`
  - `i8xx_compute_dpll()`
  - `ilk_compute_dpll()`
  - `vlv_compute_dpll()`
  - `chv_compute_dpll()`
- Top-level exported hooks:
  - `intel_dpll_init_clock_hook()`
  - `intel_dpll_crtc_compute_clock()`
  - `intel_dpll_crtc_get_dpll()`
  - `i9xx_enable_pll()`, `i9xx_disable_pll()`
  - `vlv_enable_pll()`, `vlv_disable_pll()`
  - `chv_enable_pll()`, `chv_disable_pll()`
  - `vlv_force_pll_on()`, `vlv_force_pll_off()`
  - `assert_pll_enabled()`, `assert_pll_disabled()`
  - `intel_dpll_clock_matches()`

## Control Flow

`intel_dpll_init_clock_hook()` selects the global DPLL hook table based on platform: LT PHY/Xe3, MTL, DG2, HSW+/DDI, PCH-split ILK, CHV, VLV, G4x, Pineview, i9xx, or i8xx. During a modeset, `intel_dpll_crtc_compute_clock()` clears previous DPLL state, skips disabled CRTCs, and calls the selected compute hook. `intel_dpll_crtc_get_dpll()` optionally reserves a shared DPLL through the selected get hook.

Legacy compute hooks choose a reference clock and an `intel_limit` table based on platform and output type. If the state does not already have a forced clock, they search divider combinations for the best valid PLL. The selected `struct dpll` is normalized with a calculator, translated into `dpll_hw_state`, and used to update `port_clock` and `hw.adjusted_mode.crtc_clock` where appropriate.

VLV/CHV use 100 MHz reference clocks and DPIO-backed PLL programming. `vlv_enable_pll()` first writes the refclock-only DPLL value, prepares DPIO PLL registers through `vlv_prepare_pll()`, enables the PLL, waits for lock, and writes DPLL_MD. `chv_enable_pll()` similarly enables refclock/SSC, programs CHV DPIO PLL registers, enables DCLKP, enables the PLL, handles a CHV DPLL_MD propagation workaround for non-pipe-A, and records mirrored MD state in `display->state.chv_dpll_md`.

i9xx enable sequencing writes FP registers, temporarily enables VGA mode while changing dividers, waits for clock stabilization, writes the multiplier register or DPLL again depending on generation, and repeats writes with delays. Disable paths assert the transcoder is off, preserve platform-specific required bits where needed, and clear VCO enable.

## Dependencies

This file depends on atomic and CRTC state helpers, display register definitions, display type structures, DPIO PHY mapping and sideband access, LVDS/panel/PPS helpers, and newer PHY helpers for delegated platforms. Key includes include `intel_atomic.h`, `intel_crtc.h`, `intel_de.h`, `intel_display_regs.h`, `intel_display_types.h`, `intel_dpio_phy.h`, `intel_dpll.h`, `intel_lvds.h`, `intel_panel.h`, `intel_pps.h`, `vlv_dpio_phy_regs.h`, and `vlv_sideband.h`.

It calls into the shared DPLL manager via `intel_dpll_compute()` and `intel_dpll_reserve()` for HSW+ style platforms. DG2 uses `intel_mpllb_calc_state()`. Newer platform selection recognizes LT/CX0/SNPS PHY helpers through included headers but does not implement their PLL state internally.

## Integration Points

`intel_dpll.h` exposes this file’s public interface. Modeset code calls `intel_dpll_crtc_compute_clock()` during atomic check and `intel_dpll_crtc_get_dpll()` during resource reservation. Encoder and pipe enable/disable code calls the exported PLL enable/disable and assertion helpers. `intel_dpll_mgr.c` relies on `bxt_find_best_dpll()` and `chv_calc_dpll_params()` for BXT/GLK shared port PLL calculations and frequency readback.

VLV/CHV integration with `intel_dpio_phy.c` is direct: PLL preparation and clock readout use `vlv_pipe_to_phy()`, `vlv_pipe_to_channel()`, `vlv_dpio_get/read/write/put()`, and CHV DPIO register definitions.

## Risks

- Divider search and validation are platform-specific and full of historical hardware constraints; changing loop order can affect which valid clock is chosen even when the error is similar.
- Several paths special-case LVDS SSC, dual-link LVDS, TV clocks, DSI, analog outputs, pipe B, and CHV DPLL_MD propagation. These are easy to regress with broad refactors.
- DPIO and DPLL enable sequences require specific delays, posting reads, and lock waits; removing or reordering them risks hardware lock failures.
- `crtc_state->clock_set` bypasses search and trusts the supplied divider state, so callers must ensure it is valid for the selected platform.
- Frequency comparisons are tolerant only within 1 kHz via `intel_dpll_clock_matches()`, while some readback paths involve fixed-point rounding.

## Test and Build Signals

Build coverage requires i915 display code with platform-specific register macros and DPIO helpers. Runtime signals include DRM debug messages for failed DPLL calculation, invalid clocks, DPLL lock failures, timeout messages, PPS assertion failures, and display state warnings from PLL assertions. Functional validation should include legacy LVDS/SDVO/HDMI/CRT modes, VLV/CHV DP/HDMI/DSI cases, SSC and non-SSC LVDS, suspend/resume readout, and atomic modesets that exercise both legacy per-pipe PLLs and shared-DPLL delegation.
