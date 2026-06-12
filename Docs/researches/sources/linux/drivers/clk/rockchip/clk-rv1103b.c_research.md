# Research: sources/linux/drivers/clk/rockchip/clk-rv1103b.c

## Purpose
This file defines the Clock and Reset Unit setup for the Rockchip RV1103B SoC. Its job is to describe PLLs, CPU clock transitions, mux/divider/gate topology, and the one-time initialization path that exposes those clocks to the common clock framework during device-tree based boot.

## Important APIs and Data Structures
- `struct rockchip_pll_rate_table rv1103b_pll_rates[]` supplies the supported PLL frequencies for `dpll` and `gpll`.
- `struct rockchip_cpuclk_rate_table rv1103b_cpuclk_rates[]` encodes safe CPU parent/divider transitions, with paired writes to `RV1103B_CORECLKSEL_CON(2)` for `aclk_core` and `pclk_dbg`.
- `struct rockchip_pll_clock rv1103b_pll_clks[]` declares the SoC PLL instances using the Rockchip PLL helper macros.
- `struct rockchip_clk_branch rv1103b_clk_branches[]` is the main topology table. It contains fixed factors, composites, fracmuxes, muxes, and gates for top-level clocks and multiple power domains such as NPU, VEPU, VI, DDR, PMU, and PMU1.
- `struct rockchip_clk_branch rv1103b_armclk` defines `armclk` as a mux between `armclk_gpll` and `clk_core_pvtpll`, then `rockchip_clk_register_armclk_multi_pll()` binds that mux to the CPU rate table.
- Parent-name arrays declared with `PNAME(...)` define the legal upstream sources for buses, UARTs, audio, PMU low-speed roots, PVTPLL-backed clocks, and IO-exported clocks.
- Initialization relies on Rockchip helper APIs from `clk.h`: `rockchip_clk_find_max_clk_id()`, `rockchip_clk_init()`, `rockchip_clk_register_plls()`, `rockchip_clk_register_branches()`, `rockchip_clk_register_armclk_multi_pll()`, `rockchip_register_restart_notifier()`, and `rockchip_clk_of_add_provider()`.

## Control Flow
`rv1103b_clk_init()` is the only executable entry point and is wired through `CLK_OF_DECLARE("rockchip,rv1103b-cru", ...)`, so it runs during early OF clock initialization rather than through a later platform-driver probe.

The function:
1. Computes the clock count dynamically with `rockchip_clk_find_max_clk_id(rv1103b_clk_branches, ...) + 1`.
2. Maps the CRU register window with `of_iomap(np, 0)`.
3. Creates a provider context with `rockchip_clk_init(np, reg_base, clk_nr)`.
4. Registers PLLs, then the large branch table, then the CPU clock mux/rate policy through `rockchip_clk_register_armclk_multi_pll()`.
5. Installs a restart notifier via `RV1103B_GLB_SRST_FST`.
6. Publishes the provider with `rockchip_clk_of_add_provider(np, ctx)`.
7. Performs a post-registration hardware setup step by writing `PVTPLL_SRC_SEL_PVTPLL` into the core, NPU, VI, and VEPU clock select registers so those domains source from PVTPLL-backed paths.

There is no local soft-reset registration call in this file, so the file is focused on clocks and restart handling, not reset-controller exposure.

## Dependencies
- Linux clock/provider and OF mapping infrastructure: `<linux/clk-provider.h>`, `<linux/of.h>`, `<linux/of_address.h>`.
- Clock IDs and register definitions from `<dt-bindings/clock/rockchip,rv1103b-cru.h>`.
- Rockchip clock helper macros and registration routines from local `clk.h`.
- Hardware assumptions baked into helper macros such as `PLL`, `COMPOSITE_*`, `GATE`, `MUX`, `FACTOR`, and `COMPOSITE_FRACMUX`.

## Integration Points
- Exposes clock IDs consumed by RV1103B device tree nodes and downstream drivers.
- Supplies bus and peripheral clocks for UART, SAI/audio, PWM, I2C, SDMMC, SFC, eMMC, CSI/ISP, NPU, VEPU, VI, DDR monitor, and low-power MCU blocks.
- Couples CPU DVFS behavior to the common clock framework through `armclk` and `rv1103b_cpuclk_rates[]`.
- Uses `RV1103B_GRF_SOC_STATUS0` during PLL registration, indicating integration with GRF-backed PLL status reporting.
- Sets PVTPLL source selection explicitly after registration, which means later behavior depends on this file performing those register writes successfully.

## Risks
- The driver is table-driven and register-dense; a wrong mux bit, divider width, or gate index silently misroutes a peripheral clock.
- CPU rate transitions depend on `rv1103b_cpuclk_rates[]` matching silicon timing constraints. An incorrect divider pairing can destabilize the core or debug clock tree during DVFS changes.
- The explicit PVTPLL source writes are side-effectful and unconditional. If board-specific expectations differ, this init path can override firmware-selected parents.
- Fractional clock branches are used for UART and PMU 32 kHz generation; parent-rate assumptions such as `RV1103B_FRAC_MAX_PRATE` matter even though enforcement is hidden inside shared helpers.
- This file computes `clk_nr` from the branch table only. If an ID were introduced outside the table-driven maximum accounting, the provider sizing would become incorrect.

## Test and Build Signals
- Build signal: the file is macro-heavy and compile-time validation mostly comes from matching IDs/macros in `rockchip,rv1103b-cru.h` and `clk.h`.
- Runtime success signal: `rv1103b_clk_init()` must map the register block and avoid the `pr_err()` failure paths for CRU mapping and provider creation.
- Runtime integration signal: consumers should be able to resolve the OF clock provider for `"rockchip,rv1103b-cru"` and acquire declared clocks such as UART, PMU, VI, and DDR roots.
- Restart-path signal: the registered restart notifier should provide a system reset path through `RV1103B_GLB_SRST_FST`.
- There are no self-tests in the file; practical validation is kernel boot, clock tree inspection, and exercising representative peripherals across the declared domains.
