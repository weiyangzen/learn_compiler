# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dpll_mgr.c

## Purpose

`intel_dpll_mgr.c` implements the shared display PLL abstraction for Intel platforms where PLLs are resources selected from a pool, potentially shared by multiple pipes when their hardware states match. It owns shared-DPLL discovery, atomic reservation and release, enable/disable reference tracking, platform-specific DPLL state calculation, hardware programming, readout, frequency calculation, state dumping/comparison, sanitization, and verification.

The file covers PCH PLLs, Haswell/Broadwell WRPLL/SPLL/LCPLL, Skylake/Kabylake style DPLLs, Broxton/Gemini Lake port PLLs, Ice Lake/Tiger Lake/DG1/RKL/ADL combo and TC/MG/DKL PLLs, and newer MTL/Xe3-style CX0/LT PHY PLL delegation.

## Important APIs and Data Structures

- `struct intel_dpll_funcs`: per-PLL hardware operations: `enable`, `disable`, `get_hw_state`, and optional `get_freq`.
- `struct intel_dpll_mgr`: per-platform manager operations: `compute_dplls`, `get_dplls`, `put_dplls`, optional `update_active_dpll`, optional `update_ref_clks`, `dump_hw_state`, and `compare_hw_state`.
- `struct dpll_info` arrays: static platform PLL inventories such as `pch_plls`, `hsw_plls`, `skl_plls`, `bxt_plls`, `icl_plls`, `tgl_plls`, `mtl_plls`, and `xe3plpd_plls`.
- Atomic state helpers:
  - `intel_atomic_duplicate_dpll_state()`
  - `intel_atomic_get_dpll_state()`
  - `intel_find_dpll()`
  - `intel_reference_dpll()`
  - `intel_unreference_dpll()`
  - `intel_dpll_swap_state()`
- Public resource and lifecycle APIs:
  - `intel_dpll_init()`
  - `intel_dpll_compute()`
  - `intel_dpll_reserve()`
  - `intel_dpll_release()`
  - `intel_dpll_update_active()`
  - `intel_dpll_enable()`
  - `intel_dpll_disable()`
  - `intel_dpll_readout_hw_state()`
  - `intel_dpll_sanitize_state()`
  - `intel_dpll_state_verify()`
  - `intel_dpll_verify_disabled()`
- Lookup and utility APIs:
  - `intel_get_dpll_by_id()`
  - `icl_tc_port_to_pll_id()`
  - `mtl_port_to_pll_id()`
  - `intel_dpll_get_freq()`
  - `intel_dpll_get_hw_state()`
  - `intel_dpll_dump_hw_state()`
  - `intel_dpll_compare_hw_state()`

## Control Flow

Initialization starts in `intel_dpll_init()`, which selects a manager based on platform. DG2 has no shared DPLL manager. Newer platforms select Xe3/LT, MTL/CX0, ADL, TGL, ICL, BXT, SKL, HSW, or PCH managers. The chosen `dpll_info` array is copied into `display->dpll.dplls[]`, assigning stable indices and validating bitmask-safe IDs.

During atomic check, callers first compute desired DPLL hardware state through `intel_dpll_compute()`, which dispatches to the manager’s `compute_dplls()` hook. Reservation then goes through `intel_dpll_reserve()`, which dispatches to `get_dplls()`. Reservation uses `intel_find_dpll()` to prefer an already-reserved PLL with identical hardware state and otherwise select an unused PLL from the allowed mask. The reservation is staged in duplicated atomic DPLL state through `pipe_mask`; `intel_dpll_swap_state()` later swaps that staged state into live PLLs.

Enable/disable is separate from reservation. `intel_dpll_enable()` sets bits in `active_mask` for the CRTC’s joined pipe mask; only the first active user actually calls the hardware enable hook and takes any power-domain wakeref. `intel_dpll_disable()` clears the active bits and only disables hardware when the last active user drops.

Platform compute flows differ:

- PCH/IBX/CPT mostly reserve fixed or shareable PCH DPLLs based on an already-built i9xx-style hardware state.
- HSW uses WRPLL for HDMI, LCPLL fixed rates for DP, and SPLL for analog.
- SKL computes WRPLL parameters for HDMI and link-rate selector state for DP/eDP.
- BXT/GLK maps one PLL per port, uses BXT DPIO PHY/channel mapping, uses precomputed DP divider values or `bxt_find_best_dpll()` for HDMI, and builds BXT port PLL register state.
- ICL/TGL and related platforms compute combo PHY PLL state for combo ports, and both TBT and MG/DKL PLL states for TC ports. Active DPLL selection can switch between default TBT and MG/TC PLLs depending on port mode.
- MTL delegates non-TC and TC PLL state to CX0 PLL helpers, with an always-on TBT PLL for TC mode.
- Xe3 delegates to LT PHY PLL helpers and keeps the same two-DPLL TC model.

Readout and verification use the platform `get_hw_state`, `dump_hw_state`, and `compare_hw_state` hooks. `intel_dpll_readout_hw_state()` reconstructs live software state and active masks from current CRTC states. `intel_dpll_sanitize_state()` disables enabled but unused PLLs. Verification checks on/off state, active masks, pipe masks, and hardware-state equality, with special handling for always-on and alternate port DPLLs.

## Dependencies

This file depends on register definitions and helpers for many PHY/PLL generations: BXT DPIO, DKL, MG, ICL/TGL combo PLLs, PCH reference clocks, HTI reservation masks, TC port mapping, CX0 PHY, LT PHY, and generic display MMIO helpers. Key includes include `intel_de.h`, `intel_display_regs.h`, `intel_display_types.h`, `intel_dkl_phy.h`, `intel_dkl_phy_regs.h`, `intel_dpio_phy.h`, `intel_dpll.h`, `intel_dpll_mgr.h`, `intel_hti.h`, `intel_lt_phy.h`, `intel_mg_phy_regs.h`, `intel_pch_refclk.h`, and `intel_tc.h`.

It also depends on legacy math from `intel_dpll.c` through `bxt_find_best_dpll()` and `chv_calc_dpll_params()`, and on external PHY-specific helpers such as `intel_cx0pll_calc_state()`, `intel_cx0pll_calc_port_clock()`, `intel_mtl_pll_enable()`, `intel_lt_phy_pll_calc_state()`, and LT/CX0 readout/dump/compare helpers.

## Integration Points

`intel_dpll.c` calls `intel_dpll_compute()` and `intel_dpll_reserve()` from its HSW+ clock hooks, and uses this manager as the shared PLL backend. Atomic commit code calls `intel_dpll_swap_state()`, `intel_dpll_enable()`, `intel_dpll_disable()`, `intel_dpll_release()`, and verification functions around modeset transitions. Encoder logic influences the compute/get paths via output type, port type, TC mode, MST primary port, and encoder port ID.

The manager also integrates with power domains through PLL `power_domain` metadata, with HTI through `intel_hti_dpll_mask()`, with PCH refclock setup through `intel_init_pch_refclk()`, and with display state debug through DRM printers and `INTEL_DISPLAY_STATE_WARN()`.

## Risks

- Reservation and enable tracking are distinct. Bugs that update `pipe_mask` but not `active_mask`, or vice versa, can leave hardware enabled without users or users without hardware.
- `intel_find_dpll()` uses raw hardware-state equality for most platforms. Missing masked fields, stale readback fields, or uninitialized state can prevent sharing or cause unsafe sharing.
- TC ports reserve both default/TBT and MG/TC PLLs, then choose the active one based on current mode. Release and verification must account for alternate port DPLLs or they will report false mismatches.
- Many platform blocks have hardware workarounds and reference-clock-specific masks. Examples include EHL/TGL 38.4 MHz DCO fraction handling, ADL-P CMTG clock-gating workaround, HTI DPLL exclusion, MG/DKL register masks, and CHV/BXT-style fixed-point divider assumptions.
- Newer MTL/Xe3 paths use encoder-to-PLL lookup by port. Missing or unexpected encoder mappings make readout, frequency, enable, or disable fail early.
- Several PLLs are always-on or power-domain backed; treating them like normal disableable PLLs can break CDCLK, TBT, or DC-off behavior.

## Test and Build Signals

Compile coverage should include platforms spanning PCH, HSW, SKL, BXT/GLK, ICL/TGL, MTL, and Xe3 paths because each uses different register structs and helper APIs. Runtime signals include DPLL allocation failures, PLL lock/power timeout messages, state verification warnings, dump output from hardware/software mismatch reports, and KMS debug traces showing sharing, allocation, enable, disable, readout, and sanitize decisions.

Functional validation should exercise atomic modesets with multiple pipes sharing a PLL, fastsets where hardware state should compare equal, TC mode switches between TBT and MG/TC PLLs, suspend/resume readout and sanitize, HTI-reserved PLL masks, HDMI custom clocks, DP fixed link rates, and platform-specific power-domain transitions.
