# Research: sources/linux/drivers/clk/mediatek/clk-mt6765.c

## Purpose
This is the main MT6765 clock driver, covering APMIXEDSYS, TOPCKGEN, and INFRACFG roles in one translation unit. It defines the SoC’s fixed clocks, PLL-derived factor clocks, top-level muxes with update registers, top and infra gate domains, APMIXED 26 MHz control gates, and PLL registration logic.

## Important APIs/Data Structures
Major structures include `fixed_clks`, `top_divs`, `top_muxes`, `top_clks`, `ifr_clks`, `apmixed_clks`, and `plls`. Important functions are `clk_mt6765_apmixed_probe()`, `clk_mt6765_top_probe()`, `clk_mt6765_ifr_probe()`, and the dispatcher `clk_mt6765_probe()`. The file also uses global MMIO bases `cksys_base` and `apmixed_base` for post-registration hardware programming.

## Control Flow
Probe dispatches by compatible: APMIXED probe maps registers, registers PLLs and 26 MHz gates, publishes a provider, then programs hardware mode bits in `AP_PLL_CON3`, `PLLON_CON0`, and `PLLON_CON1`; TOP probe registers fixed clocks, factors, muxes, and top gates, publishes a provider, then writes `CLK_SCP_CFG_*`; IFR probe registers infra gates and publishes the provider. All three paths share one top-level platform driver via match-data callbacks.

## Dependencies
It depends on the shared MediaTek PLL, mux, gate, and generic clock-registration helpers, plus MT6765 dt-binding IDs. The write-after-registration sequences assume specific hardware behavior outside the CCF abstraction.

## Integration Points
This file is the root of the MT6765 clock tree. Every MT6765 leaf driver in the subset depends on parent names or factor clocks defined here, and the explicit post-probe MMIO writes show it also enforces hardware-side clock-policy setup beyond mere provider registration.

## Risks
The direct register writes after provider registration are the main subtlety: they are easy to overlook but likely essential for stable hardware behavior. Because one file owns several domains and uses global base pointers, refactoring mistakes could couple unrelated probe paths incorrectly.

## Test/Build Signals
Strong signals are successful provider publication for `mediatek,mt6765-apmixedsys`, `-topckgen`, and `-infracfg`, plus stable downstream probing of audio, camera, multimedia, and storage clients. Regressions can manifest either as missing clocks or as hardware misconfiguration caused by the explicit post-probe register writes.
