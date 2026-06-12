# Research: sources/linux/drivers/clk/rockchip/clk-rk3528.c

## Purpose
This file defines the RK3528 CRU clock tree and its auxiliary GRF-backed clock pieces. It covers PLLs, CPU clock transitions, common branch clocks, optional VO/VPU-specific MMC tuning clocks, reset setup, and restart registration for the RK3528 platform.

## Important APIs/data structures
- `struct rockchip_pll_rate_table rk3528_pll_rates[]` defines supported rates for `apll`, `cpll`, `gpll`, `ppll`, and `dpll`.
- `struct rockchip_cpuclk_rate_table rk3528_cpuclk_rates[]` and `struct rockchip_cpuclk_reg_data rk3528_cpuclk_data` describe safe CPU frequency transitions and divider programming for the single `armclk`.
- `PNAME(...)` arrays encode a wide range of mux choices: PLL roots, matrix clocks, GPU/video private PLL sources, UART and I2S fractional sources, 32 kHz generation, HDMI/PCIe references, and fixed-rate bus source groups.
- `struct rockchip_pll_clock rk3528_pll_clks[]` defines the PLL register blocks, mode bits, and per-PLL flags, including a fixed-mode `ppll` and a DDR-PHY-oriented `dpll`.
- `struct rockchip_clk_branch rk3528_clk_branches[]` is the main CRU branch table. It includes matrix clocks, UART/I2S/SPDIF fractional clocks, display/video clocks, PCIe references, GMAC clocks, and many standard bus/peripheral branches.
- `struct rockchip_clk_branch rk3528_vo_clk_branches[]` and `rk3528_vpu_clk_branches[]` define MMC sample/drive clocks backed by auxiliary GRF register spaces rather than the main CRU register map.
- Probe-time objects `struct rockchip_aux_grf *vo_grf_e, *vpu_grf_e` are inserted into `ctx->aux_grf_table` with `hash_add()` so `MMC_GRF(...)` branch definitions can resolve the correct regmap backend.

## Control flow
Unlike RK3328/RK3368, this file uses a normal built-in platform driver probe path.

`clk_rk3528_probe()`:
1. Maps the main CRU register resource with `devm_platform_ioremap_resource()`.
2. Computes the base clock count from `rk3528_clk_branches[]`.
3. Optionally looks up `rockchip,rk3528-vo-grf` and `rockchip,rk3528-vpu-grf` via `syscon_regmap_lookup_by_compatible()`.
4. If those GRFs exist, recomputes `nr_clks` to include clock IDs from `rk3528_vo_clk_branches[]` and `rk3528_vpu_clk_branches[]`.
5. Allocates the provider with `rockchip_clk_init()`.
6. Registers PLLs, `armclk`, and the main branch table.
7. For each discovered auxiliary GRF, allocates a `rockchip_aux_grf`, stores its regmap/type pair in `ctx->aux_grf_table`, then registers the corresponding VO or VPU branch table.
8. Calls `rk3528_rst_init(np, reg_base)`.
9. Registers the restart notifier and publishes the provider.

This probe path is more dynamic than older files because auxiliary branch registration depends on whether the VO/VPU GRF syscon blocks are present.

## Dependencies
- Linux platform, OF, `syscon`, `regmap`, `slab`, and `minmax` infrastructure.
- Local Rockchip clock framework from `clk.h`.
- RK3528 clock IDs from `dt-bindings/clock/rockchip,rk3528-cru.h`.
- GRF status register `RK3528_GRF_SOC_STATUS0` for PLL registration.
- Auxiliary GRF compatible strings `rockchip,rk3528-vo-grf` and `rockchip,rk3528-vpu-grf`.

## Integration points
- Provides the `rockchip,rk3528-cru` OF clock provider to all RK3528 device-tree clients.
- Integrates reset handling through `rk3528_rst_init()` and reboot handling through `rockchip_register_restart_notifier()`.
- Supplies optional MMC tuning clocks through external VO/VPU GRF blocks, which is the distinctive integration point in this file.
- Exposes clocks used by CPU, UART, I2S, SPDIF, VOP/HDMI, PCIe, GMAC, SD/MMC/SDIO, GPU, and video decode blocks.
- The provider’s `aux_grf_table` is part of the contract between this SoC description and the generic `MMC_GRF` branch logic in the Rockchip clock framework.

## Risks
- Correct behavior depends on the presence and compatibility of separate VO/VPU GRF syscon providers. Missing or misdescribed syscons reduce functionality for the GRF-backed MMC clocks.
- Clock ID sizing is dynamic and depends on whether optional branch tables are included; mistakes here can cause missing clock IDs or provider array underruns.
- The driver mixes multiple register spaces: main CRU MMIO plus auxiliary regmaps. That increases integration complexity relative to single-block drivers.
- There is no explicit `rockchip_clk_protect_critical()` list in the probe path, so criticality is carried primarily through per-clock flags such as `CLK_IS_CRITICAL`.
- As with other large branch tables, a single wrong parent or register bit can misclock unrelated peripherals.

## Test/build signals
- Build signal: successful compilation requires `clk.h` support for `MMC_GRF`, auxiliary GRF handling, and the RK3528 binding IDs used in the branch tables.
- Probe/runtime signal: clean boot should show successful CRU provider creation, and optionally successful VO/VPU GRF integration when those syscons are present.
- Functional signals include CPU clock scaling, UART/I2S/SPDIF rate programming, PCIe reference generation, GMAC clocks, and MMC sample/drive tuning on SDMMC/SDIO.
- Failure indicators include `dev_err_probe()` messages for CRU mapping, GRF lookup, or provider initialization, plus peripheral regressions when optional auxiliary branches are absent or misconfigured.
