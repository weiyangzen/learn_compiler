# Research: sources/linux/drivers/clk/mediatek/clk-mt2701.c

## Purpose
This is the main MT2701 clock driver, responsible for the topckgen, infracfg, pericfg, and apmixedsys domains. It defines the primary fixed clocks, factor clocks, top-level muxes, audio dividers/gates, CPU muxes, peripheral gates, reset-controller descriptions, and PLL tables that the rest of the MT2701 subsystem-specific drivers consume.

## Important APIs/Data Structures
Major data structures include `top_fixed_clks`, `top_fixed_divs`, `top_muxes`, `top_adj_divs`, `top_clks`, `cpu_muxes`, `infra_clks`, `peri_clks`, `peri_muxs`, `apmixed_plls`, and `clk_rst_desc`. Important control entry points are `mtk_topckgen_init()`, `mtk_infrasys_init_early()`, `mtk_infrasys_init()`, `mtk_pericfg_init()`, `mtk_apmixedsys_init()`, and the top-level dispatcher `clk_mt2701_probe()`.

## Control Flow
Probe dispatches by DT compatible to one of four init functions. `topckgen` maps registers and registers fixed clocks, factors, composites, dividers, and top audio gates; `infracfg` has both an early `CLK_OF_DECLARE_DRIVER` path for CPU mux/factor availability and a later platform-driver path that adds gates and resets; `pericfg` registers gates, UART muxes, and resets; `apmixedsys` registers PLLs and a fixed HDMI reference. Each domain ends by publishing an OF clock provider.

## Dependencies
The file depends on shared MediaTek helpers for gates, composites, dividers, PLLs, CPU muxes, reset controllers, and OF provider registration. It also depends on MT2701 dt-binding IDs and on correct interaction between early-init and normal probe sequencing.

## Integration Points
This file is the root of the MT2701 clock topology. Nearly every MT2701 leaf driver in the subset references parent names defined here, and the reset descriptions exported from `infracfg` and `pericfg` are consumed by non-clock drivers as well.

## Risks
It contains both early and normal registration flows, so duplicate registration or stale `ERR_PTR(-EPROBE_DEFER)` state is a real maintenance risk. The breadth of mux parents and PLL/factor derivations also makes parent-name drift or wrong register metadata especially costly.

## Test/Build Signals
Strong signals include successful provider publication for all four compatibles, proper early CPU mux visibility, and clean registration of reset controllers. Because so many leaf drivers consume these parents, regressions here usually cascade into wide probe failures across multimedia, Ethernet, audio, and storage devices.
