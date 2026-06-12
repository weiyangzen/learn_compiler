# Research: sources/linux/drivers/gpu/drm/i915/display/intel_snps_hdmi_pll.c

## Purpose

`intel_snps_hdmi_pll.c` computes Synopsys HDMI PLL programming values for i915 display PHYs. It provides an algorithmic fallback for HDMI pixel clocks that are not covered by precomputed MPLLB tables and also computes the C10 PLL register byte state for platforms using the C10 representation.

## Important APIs/data structures

- `struct pll_output_params` is the internal normalized result of PLL computation: SSC, dividers, charge-pump values, reference scaling, fractional-N values, PMIX, multiplier, V2I, and VCO range.
- `intel_snps_hdmi_pll_compute_mpllb(struct intel_mpllb_state *pll_state, u64 pixel_clock)` fills an `intel_mpllb_state` with SNPS PHY MPLLB register fields.
- `intel_snps_hdmi_pll_compute_c10pll(struct intel_c10pll_state *pll_state, u64 pixel_clock)` fills a C10 PLL state array and common/tx selectors.
- `compute_hdmi_tmds_pll()` is the shared calculation engine for DG2-style MPLLB and C10 curves.
- `get_ana_cp_int_prop()` interpolates curve tables and derives analog charge pump integer/proportional values.
- `interp()` is a fixed-point interpolation helper using 64-bit integer arithmetic.

## Control flow

Both public compute functions define per-PHY curve tables, reference clock parameters, ref-range values, and gain settings, then call `compute_hdmi_tmds_pll()`. The shared calculation converts pixel clock to TMDS data rate, chooses the V2I range and TX clock divider, derives the VCO clock, computes integer and fractional reference divisors, chooses a curve segment, computes analog charge-pump values, and returns a normalized parameter block. The public functions then pack those values into either `intel_mpllb_state` MMIO field values or the byte-addressed `intel_c10pll_state` layout.

## Dependencies

The file depends on Linux math helpers, `intel_display_types.h` for PLL state types, `intel_snps_phy_regs.h` for MPLLB field masks, `intel_cx0_phy_regs.h` for C10 PLL field masks, and `intel_snps_hdmi_pll.h`/`intel_snps_phy.h` for declarations and related state.

## Integration points

- `intel_mpllb_calc_state()` in `intel_snps_phy.c` calls `intel_snps_hdmi_pll_compute_mpllb()` when HDMI does not match a precomputed DG2 MPLLB table.
- The generated `intel_mpllb_state` is later programmed by `intel_mpllb_enable()`.
- The C10 compute function is available to C10 PHY modeset code that needs the same HDMI TMDS PLL algorithm in the C10 byte-array format.
- Register packing uses the same field definitions read back and verified by the SNPS PHY code.

## Risks

- The calculations rely on large fixed-point constants and mixed rounding modes; small arithmetic changes can shift PLL lock behavior.
- `compute_hdmi_tmds_pll()` mutates `vco_clk` through `do_div()`, so later uses operate on the quotient rather than the original value; this is intentional-looking but easy to misread.
- Curve segment selection assumes the VCO clock falls into one of the hardcoded two-row/eight-point tables.
- Some input parameters such as `ref_range`, `ana_cp_int_gs`, and `ana_cp_prop_gs` are platform constants supplied by each public function; wrong constants produce valid-looking but incorrect register states.
- The file has no local validation of maximum/minimum HDMI pixel clock; callers must only request supported clocks.

## Test/build signals

Build signals include successful compilation of 64-bit arithmetic, `REG_FIELD_PREP()` packing, and visibility of both public functions through the header. Runtime signals are PLL lock success in `intel_mpllb_enable()`, matching state in `intel_mpllb_state_verify()`, and correct HDMI modes at pixel clocks not present in the DG2 HDMI table. Unit-style validation can compare computed register fields against known-good bspec examples for representative TMDS rates.
