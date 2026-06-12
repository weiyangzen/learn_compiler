# Research: sources/linux/drivers/gpu/drm/i915/display/intel_lt_phy.c

## Purpose
Programs Xe3/LPD LT PHY PLL, lane power, transmitter enablement, and signal levels for DP, eDP, HDMI, and TBT-related display paths.

## Important APIs and Data Structures
Exports PLL state calculation, enable/disable, port-clock calculation, HDMI state calculation, signal-level programming, state dump/compare/readout, TBT PLL state helpers, Xe3PLPD wrappers, and PLL table verification. Major data structures include `struct intel_lt_phy_pll_state`, static `intel_lt_phy_pll_params` tables for DP/eDP/HDMI, internal `struct lt_phy_params`, and per-register `phy_param_t`.

## Control Flow
State calculation selects a precomputed DP/eDP/HDMI table matching `crtc_state->port_clock`, with dynamic HDMI calculation as fallback. PLL enable pauses PSR, takes `POWER_DOMAIN_DC_OFF`, resets/readyes owned lanes, programs clock control, optionally writes VDR PLL registers, triggers rate update with P2P writes, updates `DDI_CLK_VALFREQ`, waits for PLL acknowledgements and calibration pulses, moves lanes active, enables the selected transmitters, then releases power/PSR. Disable reverses clock request, lane reset, `DDI_CLK_VALFREQ`, and MacCLK state.

## Dependencies
Depends on CX0 PHY message-bus helpers, CX0 registers, DDI buffer translation, display MMIO, DPLL manager state, HDMI helpers, panel SSC policy, PSR pause/resume, Type-C mode/pin assignment, and LT PHY register definitions.

## Integration Points
DPLL manager code uses these helpers as the hardware backend for LT PHY PLLs. Encoder enable paths call PLL enable/disable and signal-level programming. Debug/verification paths use state dump, compare, readout, and table verification helpers.

## Risks
The file mixes precomputed tables, dynamic HDMI arithmetic, fixed-point Q32 math, and strict hardware sequencing; errors can cause blank display, wrong port clocks, or failed training. Readback comparison intentionally ignores most VDR state because power gating makes it unreliable. The visible source includes duplicated or suspicious lines, including an extra closing brace after an eDP table entry, duplicate local declaration text in HDMI calculation, and duplicated lane count assignment, which are build or review risks in this snapshot.

## Test and Build Signals
Critical signals include build coverage for Xe3PLPD LT PHY, DP RBR/HBR/UHBR rates, eDP link rates, HDMI table and dynamically computed clocks, TBT alt mode, Type-C DP alt lane ownership, lane reversal, PSR interactions, DPLL state readout/compare, and `intel_lt_phy_verify_plls()` warnings.
