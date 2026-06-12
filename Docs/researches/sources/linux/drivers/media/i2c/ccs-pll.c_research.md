# Research: sources/linux/drivers/media/i2c/ccs-pll.c

## Purpose
This file implements the exported generic MIPI CCS/SMIA/SMIA++ PLL calculator. It derives valid video-timing and operational PLL tree settings from sensor limits, external clock, CSI-2 link frequency, lane model, bpp, scaling, binning, and feature flags.

## Important APIs/data structures
- `ccs_pll_calculate(struct device *dev, const struct ccs_pll_limits *lim, struct ccs_pll *pll)` is the exported GPL API.
- Helper functions `clk_div_even()`, `clk_div_even_up()`, `is_one_or_even()`, and `one_or_more()` enforce CCS divider rules.
- `bounds_check()`, `check_fr_bounds()`, `check_bk_bounds()`, and `check_ext_bounds()` validate calculated values against `struct ccs_pll_limits` and FIFO derating/overrating flags.
- `ccs_pll_calculate_op()` computes operational front/back branch values for a candidate ratio.
- `ccs_pll_calculate_vt()` derives VT dividers when OP and VT branches share the PLL tree.
- `ccs_pll_calculate_vt_tree()` and `__ccs_pll_calculate_vt_tree()` handle dual-PLL VT calculation.
- `print_pll()` and `print_pll_flags()` provide detailed debug traces.

## Control flow
The public function first normalizes lane counts when lane-speed modeling is disabled, selects OP limit/output structures depending on dual-PLL and no-OP-clock flags, validates required inputs, rejects non-integer OP pixel dividers unless flexible OP pixel clock division is allowed, derives the SDR OP system clock from CSI-2 DPHY or CPHY link frequency, and computes `pixel_rate_csi`.

It then bounds the OP pre-PLL divider range, reduces the external-clock to OP-clock ratio with `gcd()`, and iterates legal pre-PLL dividers. For each candidate it calls `ccs_pll_calculate_op()`, checks front/back bounds, and either calculates the shared VT branch or, for dual PLLs, later calculates a separate VT tree. Final success prints the complete PLL configuration; failure returns `-EINVAL` after debug messages.

## Dependencies
The file depends on Linux device logging, `gcd()`, `lcm()`, module support, and the structures/flags in `ccs-pll.h`. It uses kernel math macros and assumes integer Hertz units throughout.

## Integration points
The calculator is selected by CCS-family sensor drivers that need to program MIPI CCS, SMIA, or SMIA++ PLL registers. Callers pass sensor-specific limits and requested bus parameters, then consume the populated `vt_fr`, `vt_bk`, `op_fr`, `op_bk`, `pixel_rate_csi`, and `pixel_rate_pixel_array` fields.

## Risks
The arithmetic is dense and uses many integer divisions and rounding steps, so small flag or limit changes can shift the selected PLL solution. Unsupported FIFO derating or overrating is rejected only after pixel rates are derived. Flags such as `NO_OP_CLOCKS`, `DUAL_PLL`, `LANE_SPEED_MODEL`, DDR modes, and flexible OP pixel division substantially change the tree shape. Bad min/max limits or zero inputs return `-EINVAL`; callers need fallback modes or clear diagnostics.

## Test/build signals
Build signals include successful compilation as the `VIDEO_CCS_PLL` helper and symbol resolution for `ccs_pll_calculate`. Runtime validation includes debug traces showing legal pre-PLL, multiplier, system-divider, and pixel-divider values; calculated pixel rates within caller expectations; and CCS sensor streams starting at requested link frequencies without PLL range errors.
