# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gp10b.c

## Purpose
This file implements GP10B Tegra clocking using the Linux common clock framework rather than directly programming GPCPLL registers. It provides static GPC pstates and integrates with GK20A devfreq.

## Important APIs/Data Structures
The exported constructor is `gp10b_clk_new`. `struct gp10b_clk` is declared in `gp10b.h` and stores `nvkm_clk`, the Tegra `struct clk`, current and pending rates, and devfreq state. The `nvkm_clk_func` callbacks are `gp10b_clk_init`, `gp10b_clk_read`, `gp10b_clk_calc`, `gp10b_clk_prog`, and `gk20a_clk_tidy`.

## Control Flow
The constructor obtains `tdev->clk`, initializes static pstate list nodes and IDs, and registers with `nvkm_clk_ctor`. Init programs the highest pstate to match the BPMP default, then starts devfreq. Calculation rounds the requested GPC rate through `clk_round_rate`; programming applies it with `clk_set_rate` and refreshes cached rate.

## Dependencies
Dependencies include Linux clk APIs, Tegra device data, `gk20a_devfreq`, `gk20a.h` for `GK20A_CLK_GPC_MDIV`, and generic NVKM clock code.

## Integration Points
Devfreq dispatch in `gk20a_devfreq.c` recognizes chipset `0x13b` and fetches the devfreq pointer from `gp10b_clk`. The generic pstate worker calls the GP10B `calc`/`prog` callbacks for user and devfreq changes.

## Risks
The static pstate table assumes available BPMP/common-clock rates; unsupported rates depend on `clk_round_rate`. Init starts at highest pstate, which differs from GK20A/GM20B low-frequency init and relies on BPMP expectations.

## Test/Build Signals
Build requires common clock framework symbols and GP10B header visibility. Runtime validation should inspect actual rounded rates, devfreq OPP registration, highest-rate init, and pstate transitions through both AC and DC ustate paths.
