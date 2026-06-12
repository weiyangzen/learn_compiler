# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gk20a.c

## Purpose
This file implements GK20A Tegra GPU GPCPLL clocking, static pstates, dynamic NDIV sliding, and devfreq initialization. It provides common helpers later reused by GM20B and declares the GK20A clock constructor.

## Important APIs/Data Structures
Exported helpers include `gk20a_pllg_read_mnp`, `gk20a_pllg_write_mnp`, `gk20a_pllg_calc_rate`, `gk20a_pllg_calc_mnp`, `gk20a_clk_read`, `gk20a_clk_calc`, `gk20a_clk_prog`, `gk20a_clk_tidy`, `gk20a_clk_setup_slide`, `gk20a_clk_fini`, `gk20a_clk_ctor`, and `gk20a_clk_new`. Core data structures are `gk20a_clk_pllg_params`, `gk20a_pll`, `gk20a_clk`, and static `gk20a_pstates`.

## Control Flow
The constructor fills static pstate list links, captures Tegra parent clock rate, and registers with `nvkm_clk_ctor`. Init exits IDDQ, initializes output dividers, configures slide steps, programs the lowest pstate, and starts devfreq. Reclocking calculates M/N/PL, tries a smooth NDIV slide when possible, falls back to full MNP programming, then leaves no tidy work.

## Dependencies
The file depends on Tegra clock access, MMIO register definitions from `gk20a.h`, timer waits, the shared clock framework, and `gk20a_devfreq`.

## Integration Points
GM20B uses many of these helpers and overrides divider conversion/DVFS behavior. Devfreq uses `nvkm_clk_ustate` to select static pstates. Generic pstate logic in `base.c` consumes the static pstate array.

## Risks
Parent clock rates outside the explicit slide-step table fail init. PLL lock and dynamic ramp timeouts surface as reclock failures. `gk20a_clk_new` assigns divider callbacks after `gk20a_clk_ctor`, while constructor logging and setup code assume fields are ready later during init.

## Test/Build Signals
Build requires Tegra and devfreq conditionals to line up. Runtime tests should cover boot init, suspend fini to IDDQ, devfreq-driven pstate changes, and parent-rate variants of 12, 12.8, 13, 19.2, and 38.4 MHz.
