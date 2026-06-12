# Research: sources/linux/drivers/gpu/drm/sprd/megacores_pll.c

## Purpose
Calculates and programs Megacores D-PHY PLL and timing registers for the Unisoc MIPI DSI host.

## Important APIs/data structures
Exports `dphy_pll_config()` and `dphy_timing_config()`. Uses `struct dphy_pll` and `struct dsi_context` from `sprd_dsi.h`.

## Control flow
`dphy_pll_config()` copies the attached panel's `hs_rate` into PLL state, computes VCO/output divider/fractional-N parameters, and writes test-interface registers through regmap. `dphy_timing_config()` derives UI/byte clock timings and writes request, prepare, zero, trail, exit, and clock-post timing registers.

## Dependencies
Depends on regmap, arithmetic helpers including `do_div()`, DRM logging, and DSI context populated by `sprd_dsi.c`.

## Integration points
Called by `sprd_dphy_init()` before enabling PHY reset/shutdown bits and waiting for PLL lock.

## Risks
Frequency calculation accepts only VCO candidates in the 750-1500 MHz range. Timing formulas are hardware-specific and mostly silent on regmap write failures. A bad `hs_rate` from the DSI device can fail init or produce unstable link timing.

## Test/build signals
Builds into `sprd-drm.o`. Runtime signal is successful `dphy_wait_pll_locked()` after these functions run.
