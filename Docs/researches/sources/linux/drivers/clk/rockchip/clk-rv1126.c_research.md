# Research: sources/linux/drivers/clk/rockchip/clk-rv1126.c

## Purpose
This file defines two closely related clock providers for the RV1126 family: the main CRU and the PMU CRU. It describes PLLs, CPU clock policy, branch clocks, Ethernet-specific muxing, reset-controller setup, restart support, and critical-clock protection for a media-heavy SoC with both system and PMU clock domains.

## Important APIs and Data Structures
- `struct rockchip_pll_rate_table rv1126_pll_rates[]` supplies the supported PLL operating points used by both PMU and main CRU PLL declarations.
- `enum rv1126_pmu_plls` and `enum rv1126_plls` split the PMU-side `gpll` from the main `apll`, `dpll`, `cpll`, and `hpll`.
- `struct rockchip_cpuclk_rate_table rv1126_cpuclk_rates[]` and `struct rockchip_cpuclk_reg_data rv1126_cpuclk_data` define `armclk` transition policy for the main CPU domain.
- `struct rockchip_pll_clock rv1126_pmu_pll_clks[]` and `rv1126_pll_clks[]` declare the two PLL groups.
- `struct rockchip_clk_branch rv1126_clk_pmu_branches[]` models PMU-local clocks such as RTC32K, PMU UART, and PMU-side support logic.
- `struct rockchip_clk_branch rv1126_clk_branches[]` is the main SoC clock tree and covers UARTs, I2S, audio PWM, VOP pixel clocks, USB, GMAC, display and camera PHY support, buses, memory/video/media domains, and other peripheral clocks.
- `static const char *const rv1126_cru_critical_clocks[]` enumerates roots that must remain enabled, including `gpll`, `cpll`, `hpll`, `armclk`, debugger/PMU/bus roots, DDR, and selected USB/media interconnect clocks.
- `struct clk_rv1126_inits` plus two `of_device_id` match entries dispatch compatible strings to either PMU CRU or main CRU initialization.
- The file uses Rockchip helper APIs such as `rockchip_clk_init()`, `rockchip_clk_register_plls()`, `rockchip_clk_register_armclk()`, `rockchip_clk_register_branches()`, `rockchip_register_softrst()`, `rockchip_register_restart_notifier()`, `rockchip_clk_protect_critical()`, and `rockchip_clk_of_add_provider()`.

## Control Flow
Unlike the older `CLK_OF_DECLARE` style files, this one uses a built-in platform driver with `builtin_platform_driver_probe(clk_rv1126_driver, clk_rv1126_probe)`.

`clk_rv1126_probe()`:
1. Looks up `of_device_get_match_data(&pdev->dev)`.
2. Selects either `rv1126_clk_init()` for `"rockchip,rv1126-cru"` or `rv1126_pmu_clk_init()` for `"rockchip,rv1126-pmucru"`.
3. Invokes the chosen initializer on the device node.

`rv1126_pmu_clk_init()`:
1. Maps the PMU CRU register block.
2. Creates a provider with `rockchip_clk_init(..., CLKPMU_NR_CLKS)`.
3. Registers the PMU PLL table and PMU branch table.
4. Registers a 2-bank PMU soft-reset controller.
5. Publishes the PMU clock provider.

`rv1126_clk_init()`:
1. Maps the main CRU register block.
2. Creates a provider with `rockchip_clk_init(..., CLK_NR_CLKS)`.
3. Registers main PLLs.
4. Registers `armclk` using the CPU clock register description and rate table.
5. Registers the main branch table.
6. Registers a 15-bank soft-reset controller.
7. Registers a restart notifier through `RV1126_GLB_SRST_FST`.
8. Protects the clocks in `rv1126_cru_critical_clocks[]`.
9. Publishes the OF clock provider.

## Dependencies
- Linux framework headers: `<linux/clk-provider.h>`, `<linux/module.h>`, `<linux/of.h>`, `<linux/of_address.h>`, `<linux/platform_device.h>`, and `<linux/syscore_ops.h>`.
- Clock IDs and register constants from `<dt-bindings/clock/rockchip,rv1126-cru.h>`.
- Shared Rockchip clock support from local `clk.h`.
- Specialized helper macros used in the branch tables, including `MUXGRF` and `MUXTBL`, which show dependency on GRF-backed mux handling and lookup-table based mux encodings.

## Integration Points
- Provides two device tree clock providers: `"rockchip,rv1126-cru"` and `"rockchip,rv1126-pmucru"`.
- The main branch table integrates with major SoC blocks including USB host/OTG, GMAC, VOP/display clocks, multiple UARTs, I2S/audio, JPEG/decoder/interconnect clocks, and camera/display PHY support.
- GMAC clocking is an especially tight integration point: mux control spans normal CRU registers (`RV1126_GMAC_CON`) and a system GRF register (`RV1126_GRF_IOFUNC_CON1`) for source selection.
- The file exposes reset controllers for both PMU and main domains, so reset consumers and clock consumers share this initialization path.
- Critical clock protection affects system-wide late clock gating behavior and is central for stable DDR, PMU, and bus operation.

## Risks
- The dual-provider design means regressions can be domain-specific; a fix in main CRU logic does not automatically cover PMU CRU behavior.
- Ethernet clock configuration depends on mixed register spaces plus a non-linear mux table `rgmii_mux_idx[]`; mistakes here can break MAC timing while leaving the rest of the clock tree apparently healthy.
- Fractional clocks are used heavily for RTC32K, UARTs, I2S, audio PWM, and display pixel clocks. Parent-rate constraints such as `RV1126_FRAC_MAX_PRATE` and `RV1126_CSIOUT_FRAC_MAX_PRATE` are easy to violate if shared helpers or parent clocks change.
- CPU stability depends on `rv1126_cpuclk_rates[]` and `rv1126_cpuclk_data` staying aligned with hardware mux/divider semantics.
- Manual critical-clock lists can become stale as the topology evolves, causing late boot or runtime hangs when a newly essential root is not protected.

## Test and Build Signals
- Build signal: successful compilation requires synchronized dt-binding IDs, register macros, and helper macro signatures across both CRU domains.
- Probe signal: the built-in driver must match one of the two compatible strings and return non-error match data; otherwise initialization aborts with `-EINVAL`.
- Runtime signal: both providers should register successfully, enabling device-tree consumers in PMU and main domains to resolve clocks.
- Reset signal: PMU reset consumers depend on the 2-bank PMU soft-reset registration, and main-domain reset consumers depend on the 15-bank CRU registration.
- Functional signal: network, USB, UART, audio, and display/camera drivers should be able to request rates and enable clocks through the declared tree; GMAC and fracmux-heavy peripherals are likely early regressions if topology changes.
