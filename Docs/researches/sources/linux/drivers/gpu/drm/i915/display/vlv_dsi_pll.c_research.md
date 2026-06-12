# Research: sources/linux/drivers/gpu/drm/i915/display/vlv_dsi_pll.c

## Purpose
`vlv_dsi_pll.c` computes, programs, reads, disables, and asserts MIPI DSI PLL/clocks for Valleyview/Cherryview and Broxton/Geminilake platforms. It converts panel pixel clocks to DSI link rates, chooses hardware divider values, manages lock polling, and programs BXT/GLK escape/RX/TX clock dividers.

## Important APIs/Data Structures
- VLV/CHV APIs: `vlv_dsi_pll_compute()`, `vlv_dsi_pll_enable()`, `vlv_dsi_pll_disable()`, `vlv_dsi_get_pclk()`, and `vlv_dsi_reset_clocks()`.
- BXT/GLK APIs: `bxt_dsi_pll_compute()`, `bxt_dsi_pll_enable()`, `bxt_dsi_pll_disable()`, `bxt_dsi_pll_is_enabled()`, `bxt_dsi_get_pclk()`, and `bxt_dsi_reset_clocks()`.
- Assertion helpers: `assert_dsi_pll_enabled()` and `assert_dsi_pll_disabled()`.
- Internal helpers: `dsi_clk_from_pclk()`, `dsi_calc_mnp()`, `vlv_dsi_pclk()`, `bxt_dsi_pclk()`, `glk_dsi_program_esc_clock()`, and `bxt_dsi_program_clocks()`.
- `lfsr_converts[]` maps VLV/CHV M divider values to hardware seeds.

## Control Flow
For VLV/CHV, `vlv_dsi_pll_compute()` derives the link clock from pixel clock, bpp, and lane count, then `dsi_calc_mnp()` searches valid M/P/N combinations and writes the chosen divider/control fields into `config->dsi_pll`. `vlv_dsi_pll_enable()` programs CCK sideband PLL registers, waits after ungating, enables the VCO, and polls for `DSI_PLL_LOCK`. Readout reverses the divider fields through `vlv_dsi_pclk()`.

For BXT/GLK, `bxt_dsi_pll_compute()` converts the link clock into a PLL ratio, checks platform-specific ratio bounds, selects MIPI A/C 16x dividers, and applies the PVD ratio rule for low Broxton ratios. `bxt_dsi_pll_enable()` writes `BXT_DSI_PLL_CTL`, programs per-port or GLK escape clocks, enables the PLL, and waits for `BXT_DSI_PLL_LOCKED`.

Disable paths clear the enable/VCO bits and wait for lock deassertion where supported. Reset paths clear programmed clock-divider fields and force `CLOCKSTOP` in `MIPI_EOT_DISABLE`.

## Dependencies
- Includes `vlv_dsi_pll_regs.h`, `vlv_sideband.h`, `intel_de.h`, `intel_display_types.h`, and `intel_dsi.h`.
- Uses CCK IOSF sideband for VLV/CHV and display engine MMIO for BXT/GLK.
- Consumes `intel_dsi` fields such as `pclk`, `pixel_format`, `lane_count`, and active ports.

## Integration Points
- Called by `vlv_dsi.c` during compute, pre-enable, post-disable, hardware readout, and unprepare.
- Uses register definitions from `vlv_dsi_pll_regs.h` and `vlv_dsi_regs.h`.
- `bxt_dsi_pll_is_enabled()` protects DSI register readout from invalid-divider machine hangs.

## Risks
- Clock math must match hardware diagrams; off-by-one divider encoding or wrong rounding can cause link-rate mismatch or PLL lock failures.
- `dsi_calc_mnp()` only accepts target link clocks in a fixed 300000-1150000 kHz range.
- `has_dsic_clock()` currently returns true only for Broxton, so GLK code intentionally ignores DSIC divider validation/programming.
- BXT/GLK dividers are split across fields; reset/program paths must clear all related masks for each port.
- Assertion helpers read VLV CCK PLL state and are not a substitute for BXT/GLK lock validation.

## Test/Build Signals
- Build coverage comes from DSI display objects.
- Runtime signals include `DSI PLL lock failed`, `Timed out waiting for DSI PLL to lock`, and invalid divider debug logs.
- Important validation is modeset and resume testing across VLV, CHV, BXT, and GLK panels with single-link and dual-link DSI configurations.
