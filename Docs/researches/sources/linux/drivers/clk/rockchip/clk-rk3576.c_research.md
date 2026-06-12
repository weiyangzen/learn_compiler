# Research: sources/linux/drivers/clk/rockchip/clk-rk3576.c

## Purpose
This file implements the RK3576 CRU clock provider. Compared with the RK356x drivers, it models a larger and more heterogeneous SoC: multiple PLL families, separate big and little CPU clock domains, CCI clock coordination, extensive multimedia and I/O trees, PMU-local clocks, and GRF-backed clocks that require auxiliary regmap access beyond the main CRU MMIO window.

## Important APIs/data structures
`rk3576_pll_rates[]` and `rk3576_ppll_rates[]` are the PLL rate tables. The main table uses `RK3588_PLL_RATE(...)`, reflecting a newer PLL programming model than the RK3562/RK3568 files. `ppll` has its own limited rate table.

`rk3576_pll_clks[]` defines seven PLLs: `bpll`, `lpll`, `vpll`, `aupll`, `cpll`, `gpll`, and `ppll`. Several are registered from distinct mode/control bases such as `RK3576_BPLL_MODE_CON0`, `RK3576_LPLL_MODE_CON0`, and `RK3576_MODE_CON0`.

CPU clocks are split:
- `rk3576_cpubclk_rates[]` and `rk3576_cpubclk_data` describe the big-core cluster clock (`ARMCLK_B`).
- `rk3576_cpulclk_rates[]` and `rk3576_cpulclk_data` describe the little-core cluster clock (`ARMCLK_L`).

The little-core rate table also carries `pre_muxs` and `post_muxs` programming through `RK3576_CCI_CLKSEL4(...)`, showing that CCI muxing must be temporarily adjusted around some CPU clock transitions.

`rk3576_clk_branches[]` is the main topology table and is especially broad. It includes fixed factors, top-level derived roots, audio fractional paths, UART roots, bus/center/DDR/NPU/GPU/video/USB/PCIe/SDGMAC/PMU domains, plus GRF-driven gates and muxes such as `GATE_GRF(...)` and `MUXGRF(...)`.

The init path also uses `struct rockchip_aux_grf`, `struct regmap *`, and `ctx->aux_grf_table`. Those structures are important because RK3576 clock registration needs access to PMU0 GRF and IOC GRF blocks in addition to the CRU registers.

## Control flow
`rk3576_clk_init()` is the sole initialization path. It first computes the provider size from the highest clock ID in `rk3576_clk_branches[]`, then resolves two auxiliary syscon regmaps with `syscon_regmap_lookup_by_compatible()` for `rockchip,rk3576-pmu0-grf` and `rockchip,rk3576-ioc-grf`.

Only after those syscon lookups succeed does it map the CRU MMIO with `of_iomap()` and create the provider with `rockchip_clk_init()`.

A notable RK3576-specific control-flow step follows provider creation:
1. Allocate `rockchip_aux_grf` storage for PMU0 GRF.
2. Fill in the regmap pointer and `grf_type_pmu0`.
3. Insert it into `ctx->aux_grf_table` via `hash_add()`.
4. Allocate a second `rockchip_aux_grf` for IOC GRF.
5. Fill in `grf_type_ioc` and hash it into the same table.

After auxiliary GRFs are attached, the driver registers PLLs, registers `armclk_l` and `armclk_b`, registers the full branch table, initializes reset support with `rk3576_rst_init()`, registers the restart notifier, and finally publishes the provider.

The file includes explicit failure labels. If provider creation fails, it jumps to `err_unmap`. If IOC GRF auxiliary allocation fails after PMU0 auxiliary allocation succeeded, it frees the PMU0 auxiliary object and unmaps the CRU. The code does not attempt a broader unwind after successful registration because the rest is considered one-way init.

Like the other Rockchip files, the init function is exported through `CLK_OF_DECLARE(...)`, and the platform driver probe dispatches through `device_get_match_data()` for the `rockchip,rk3576-cru` compatible.

## Dependencies
This file depends on generic Linux clock and OF infrastructure plus `linux/mfd/syscon.h`, `linux/slab.h`, and `regmap`-backed syscon support. Those extra dependencies are not incidental; they are required for GRF-controlled clock paths.

Local and SoC-specific dependencies include `clk.h`, `dt-bindings/clock/rockchip,rk3576-cru.h`, `rk3576_rst_init()`, and the Rockchip helper APIs for PLL, armclk, branch, restart, and provider registration.

The GRF-backed branch entries require the common Rockchip framework to look up auxiliary GRF handles from `ctx->aux_grf_table` by type. This file prepares that side-channel state explicitly, which is a key dependency not present in the simpler RK3562 file.

## Integration points
The device-tree integration point is `rockchip,rk3576-cru`, but the file also implicitly requires two additional syscon nodes to exist and be discoverable by compatible string:
- `rockchip,rk3576-pmu0-grf`
- `rockchip,rk3576-ioc-grf`

Without those syscon providers, RK3576 clock initialization aborts before CRU registration completes.

The driver integrates with multiple SoC subsystems:
- Big and little CPU clusters through separate `armclk_b` and `armclk_l`.
- CCI clock switching via `pre_muxs`/`post_muxs` in little-core rate transitions.
- Audio through many fractional-source and internal-audio clocks, plus GRF-routed SAI MCLK outputs to pads.
- NPU/GPU/video/codec/display through dedicated roots and intermediate clocks.
- Storage and connectivity through eMMC, SDMMC, SDIO, FSPI, UFS, USB3, PCIe, SATA, GMAC, and PHY reference sources.
- PMU/always-on functionality through PMU roots, PMU timers, PMU watchdog, PMU UART/I2C/PWM, and PMU PHY reference clocks.

The `MUXGRF` clocks near the end of the branch table, such as `clk_phy_ref_src`, `clk_usbphy_ref_src`, `clk_cpll_ref_src`, and `clk_aupll_ref_src`, make the auxiliary PMU0 GRF integration concrete. Similarly, `GATE_GRF` entries for SAI MCLK outputs indicate IOC/GRF-mediated pad routing.

## Risks
RK3576 has the highest integration complexity of the three files. The largest risk is that clock registration depends on both CRU MMIO and auxiliary GRF regmaps. Missing or mismatched syscon compatibles cause the entire clock provider setup to fail early.

The separate big/little CPU rate tables and CCI pre/post mux programming raise the risk of unstable CPU frequency transitions if any divider, mux, or sequencing entry is wrong.

Because the file uses GRF-backed clock controls, bugs are not limited to wrong CRU register offsets. An incorrect `grf_type_*` association or a missing `hash_add()` path could break only the subset of clocks that are controlled through auxiliary regmaps, which makes failures more selective and harder to debug.

The branch table is extremely large and spans many power/performance domains. A small parent-list or bitfield error can have non-local effects, especially where `CLK_SET_RATE_PARENT`, `CLK_SET_RATE_NO_REPARENT`, critical gates, or shared top-level derived clocks are involved.

The init path frees only the PMU0 auxiliary object on the `err_free_pmu0` branch and does not show cleanup for a successfully allocated IOC auxiliary object in later failure scenarios, though later failures are not explicitly handled. That is acceptable for one-shot early boot in practice but still reflects asymmetric cleanup semantics.

## Test/build signals
Successful compilation validates a wide surface area: new-style PLL rate macros, dual ARM clock registration, auxiliary GRF support, GRF-backed mux/gate descriptors, and the large RK3576 clock ID/register macro set.

Boot/runtime signals include the absence of these explicit failures:
- `could not get PMU0 GRF syscon`
- `could not get IOC GRF syscon`
- `could not map cru region`
- `rockchip clk init failed`

Functional signals implied by the file include:
- Both CPU clusters changing frequency correctly.
- CCI-dependent CPU transitions remaining stable.
- Audio MCLK output routing working for SAI interfaces.
- Multimedia engines, display pipelines, and NPU/GPU blocks receiving expected roots.
- PMU timers, watchdogs, UART/I2C/PWM, and PHY reference consumers functioning.
- Reboot/reset working through the registered restart notifier and reset init path.

Because several clocks are marked `CLK_IS_CRITICAL` inline, sustained system stability after late init and unused-clock pruning is another practical validation signal for this file.
