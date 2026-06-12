# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp4/mdp4_lvds_pll.c

## Purpose
`mdp4_lvds_pll.c` registers a simple LVDS PLL clock provider for MDP4 LCDC/LVDS output and provides the LCDC clock to the encoder.

## Important APIs/Data Structures
`struct mdp4_lvds_pll` embeds `clk_hw`, stores the DRM device, and remembers the requested pixel clock. `struct pll_rate` maps supported rates to register/value programming sequences. Public API is `mdp4_get_lcdc_clock()`.

## Control Flow
`mdp4_get_lcdc_clock()` initializes/registers the PLL clock provider, then tries to get `lcdc_clk`; if absent, it falls back to using the PLL clock directly. Clock ops choose the closest supported PLL table rate, program LVDS PLL control registers on enable, spin until the lock register is set, clear PHY/PLL registers on disable, return stored rate, and store requested rates.

## Dependencies
It depends on Linux clock provider APIs, device-managed clock registration, OF clock providers, `mdp4_kms.h`, and MDP4 LVDS PHY/PLL register macros.

## Integration Points
The LCDC encoder calls `mdp4_get_lcdc_clock()` during initialization. The clock provider uses the DRM device's private KMS pointer to write MDP4 registers.

## Risks
The frequency table currently has a single rate entry, so rate selection is very limited. PLL enable busy-waits indefinitely for lock with `cpu_relax()` and no timeout. `find_rate()` assumes the table is sorted and nonempty. Register sequences are hard-coded and may not cover other panels or SoCs.

## Test/Build Signals
Build validates clock-provider API usage. Runtime signals include successful provider registration, LCDC clock acquisition/fallback, `clk_round_rate()` matching requested modes where possible, and no hangs waiting for `REG_MDP4_LVDS_PHY_PLL_LOCKED`.
