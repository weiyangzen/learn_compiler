# Research: sources/linux/drivers/clk/rockchip/clk-rv1108.c

## Purpose
This file implements the RV1108 CRU description for the Linux common clock framework. It models the SoC PLLs, CPU clock switching policy, peripheral clock tree, soft-reset registration, and restart handling so device-tree consumers can request and manage RV1108 clocks.

## Important APIs and Data Structures
- `struct rockchip_pll_rate_table rv1108_pll_rates[]` is the main frequency table for `apll` and `gpll`; `dpll` is declared without a local rate table.
- `struct rockchip_cpuclk_rate_table rv1108_cpuclk_rates[]` defines safe CPU operating points together with the required peripheral divider updates.
- `struct rockchip_cpuclk_reg_data rv1108_cpuclk_data` describes how `rockchip_clk_register_armclk()` should manipulate core mux/divider fields for the single-core ARM clock domain.
- `struct rockchip_pll_clock rv1108_pll_clks[]` instantiates `apll`, `dpll`, and `gpll`.
- `struct rockchip_clk_branch rv1108_clk_branches[]` is the core topology table. It covers display, VIO, ISP, HDMI, CVBS, bus/peripheral, MMC, UART, I2S, crypto, SPI, I2C, MAC, Wi-Fi, CIF, DSP, DDR, and PMU-adjacent clocks.
- `static const char *const rv1108_critical_clocks[]` lists clocks that must not be gated by the framework, including `aclk_core`, bus/peripheral roots, DDR-related clocks, and PMU clocks.
- Registration uses Rockchip helper functions from `clk.h`, especially `rockchip_clk_init()`, `rockchip_clk_register_plls()`, `rockchip_clk_register_branches()`, `rockchip_clk_protect_critical()`, `rockchip_clk_register_armclk()`, `rockchip_register_softrst()`, `rockchip_register_restart_notifier()`, and `rockchip_clk_of_add_provider()`.

## Control Flow
`rv1108_clk_init()` is bound by `CLK_OF_DECLARE("rockchip,rv1108-cru", ...)`, so initialization happens during OF clock setup.

The function performs the following sequence:
1. Maps the CRU registers with `of_iomap(np, 0)`.
2. Allocates a clock-provider context with `rockchip_clk_init(np, reg_base, CLK_NR_CLKS)`.
3. Registers the PLL table using `RV1108_GRF_SOC_STATUS0` as the PLL status offset.
4. Registers the full branch topology from `rv1108_clk_branches[]`.
5. Calls `rockchip_clk_protect_critical()` for the clocks in `rv1108_critical_clocks[]`.
6. Registers `armclk` with `rockchip_clk_register_armclk()`, tying the mux parents in `mux_armclk_p` to `rv1108_cpuclk_data` and `rv1108_cpuclk_rates[]`.
7. Registers a soft-reset controller over 13 reset banks starting at `RV1108_SOFTRST_CON(0)`.
8. Registers a restart notifier using `RV1108_GLB_SRST_FST`.
9. Publishes the OF clock provider.

The control path is straight-line after initialization succeeds; errors only abort early for missing register mapping or provider creation.

## Dependencies
- Core Linux APIs from `<linux/clk-provider.h>`, `<linux/io.h>`, `<linux/of.h>`, `<linux/of_address.h>`, and `<linux/syscore_ops.h>`.
- Clock ID definitions from `<dt-bindings/clock/rv1108-cru.h>`.
- Rockchip-specific registration and macro support from local `clk.h`.
- Implicit dependence on common Rockchip clock macros such as `PLL`, `COMPOSITE`, `COMPOSITE_NOGATE`, `COMPOSITE_FRACMUX`, `GATE`, `MUX`, `FACTOR`, and inverter helpers.

## Integration Points
- Serves as the CRU provider for device tree compatible `"rockchip,rv1108-cru"`.
- Supplies clocks to display and media blocks such as VOP, HDMI, CVBS, ISP, RGA, CIF, and multiple I2S engines.
- Provides bus/peripheral roots used across timer, SPI, UART, I2C, crypto, DDR, and PMU-facing logic.
- Exposes a reset controller via `rockchip_register_softrst()`, so reset consumers depend on this file in addition to clock consumers.
- Protects critical fabric and DDR clocks from automatic disable, which directly affects kernel-wide late-init clock gating behavior.

## Risks
- This file mixes many unrelated domains in one branch table; accidental edits can regress far-away peripherals because IDs, gates, and parent arrays are densely packed.
- CPU clock safety depends on `rv1108_cpuclk_rates[]` and `rv1108_cpuclk_data` matching hardware transition requirements. A bad divider or mux field can break DVFS or boot stability.
- Critical-clock protection is manual. Omitting a required root from `rv1108_critical_clocks[]` can lead to subtle runtime hangs once unused clocks are disabled.
- Some branches are marked `CLK_IGNORE_UNUSED`, which avoids shutdown but can also mask dependency mistakes and keep bad topology alive until runtime.
- The branch table contains display/audio fracmux paths and multiple external-input muxes; incorrect parent selection can produce hard-to-diagnose timing failures without compile-time errors.

## Test and Build Signals
- Build signal: this file should compile only when its register macros, clock IDs, and helper macros remain consistent with `rv1108-cru.h` and `clk.h`.
- Boot/runtime signal: successful initialization avoids the logged errors for CRU mapping and provider creation, then registers the `"rockchip,rv1108-cru"` provider.
- Functional signal: drivers for UART, I2S, MMC, VOP/HDMI, ISP, and MAC should resolve their clocks and transition rates through the published tree.
- Reset-path signal: reset consumers should be able to use the 13-bank soft-reset controller registered from `RV1108_SOFTRST_CON(0)`.
- Stability signal: the listed critical clocks should remain protected during unused-clock cleanup; regressions typically show up as bus, DDR, or PMU instability after boot rather than at compile time.
