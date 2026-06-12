# Research: sources/linux/drivers/gpu/drm/i915/display/intel_snps_phy.c

## Purpose

`intel_snps_phy.c` implements i915 support for Synopsys display PHYs, especially DG2-style MPLLB programming. It handles PHY calibration checks, PSR power-state requests, lane signal level programming, precomputed PLL state tables for DP/eDP/HDMI, HDMI PLL fallback computation, MPLLB enable/disable/readout, port clock reconstruction, and software-versus-hardware PLL state verification.

## Important APIs/data structures

- Public PHY helpers: `intel_snps_phy_wait_for_calibration()`, `intel_snps_phy_update_psr_power_state()`, and `intel_snps_phy_set_signal_levels()`.
- MPLLB lifecycle APIs: `intel_mpllb_calc_state()`, `intel_mpllb_enable()`, `intel_mpllb_disable()`, `intel_mpllb_readout_hw_state()`, `intel_mpllb_calc_port_clock()`, and `intel_mpllb_state_verify()`.
- Precomputed `struct intel_mpllb_state` tables cover DG2 DP RBR/HBR/UHBR rates, DG2 eDP rates, and many DG2 HDMI clocks.
- `intel_mpllb_tables_get()` chooses the table family based on encoder/output type in the CRTC state.
- `struct intel_mpllb_state` fields are packed register images for SNPS PHY MPLLB CP, DIV, DIV2, FRACN, SSC, SSC step, and reference-control state.

## Control flow

Calibration handling scans all PHYs and records failed SNPS PHY calibration bits in `display->snps.phy_failed_calibration`. Signal level programming obtains the encoder buffer translation table and writes per-lane main/pre/post cursor values to `SNPS_PHY_TX_EQ()`.

PLL state calculation first selects a table for eDP, DP, or HDMI. It copies the exact precomputed state when `crtc_state->port_clock` matches a table entry. For HDMI clocks not present in the table, it calls `intel_snps_hdmi_pll_compute_mpllb()` to calculate state algorithmically. Non-HDMI misses fail with `-EINVAL`.

PLL enable writes the computed MPLLB registers, enables the associated DPLL enable register, then rewrites `SNPS_PHY_MPLLB_DIV` with `SNPS_PHY_MPLLB_FORCE_EN` and waits for lock. Disable clears `PLL_ENABLE`, clears force-enable, and waits for lock clear. Readout collects the programmed registers, masks firmware-owned reference-control bits to the expected field, and removes the force-enable bit before comparing against software state. Verification runs during DG2 active modeset/fastset commits and reports any MPLLB register mismatches.

## Dependencies

This file depends on i915 register access helpers, display register definitions, DDI buffer translation, display state types, display utility helpers, SNPS PHY register definitions, and the HDMI PLL computation module. It also uses platform and output-type predicates such as `display->platform.dg2`, `intel_crtc_has_type()`, `intel_crtc_has_dp_encoder()`, and `intel_encoder_to_phy()`.

## Integration points

- Modeset clock calculation calls `intel_mpllb_calc_state()` to populate `crtc_state->dpll_hw_state.mpllb`.
- Encoder enable/disable paths call `intel_mpllb_enable()` and `intel_mpllb_disable()` to program per-port PLL hardware instead of shared DPLL framework handling.
- DDI signal training uses `intel_snps_phy_set_signal_levels()` to translate selected DDI levels into SNPS TX EQ register fields.
- PSR handling uses `intel_snps_phy_update_psr_power_state()` to update lane disable power-state requests.
- Atomic state verification uses `intel_mpllb_state_verify()` as a hardware readback guard.

## Risks

- The large precomputed PLL tables are magic hardware values; transcription errors can cause PLL lock failures or marginal display links.
- HDMI table misses fall back to algorithmic computation, while DP/eDP misses fail; callers must supply exact supported DP/eDP clocks.
- The enable sequence order matters: force-enable is set only after enabling so the PLL samples divider values correctly.
- Reference control is firmware-owned, so verification intentionally masks to only the documented field; comparing more bits would create false mismatches.
- `intel_mpllb_calc_port_clock()` currently selects a 100 MHz refclk through a disabled `if (0)` branch for 38.4 MHz, which is a potential future-platform hazard.
- Calibration failures are recorded for later output skipping, so consumers must respect `display->snps.phy_failed_calibration`.

## Test/build signals

Build coverage should catch table initializer type/field mismatches, exported prototype consistency with `intel_snps_phy.h`, and register macro use. Runtime signals include PHY calibration timeout bits, PLL lock/clear wait messages, successful modesets at every table clock, HDMI fallback modes, signal-level writes during link training, and `intel_mpllb_state_verify()` mismatch warnings after modeset or fastset commits.
