# Research: sources/linux/drivers/clk/rockchip/clk-rk3328.c

## Purpose
This file describes the clock tree for the Rockchip RK3328 clock and reset unit (CRU). It encodes the SoC-specific PLL rate tables, CPU clock divider rules, parent selections, and hundreds of branch clocks so the common Rockchip clock framework can expose stable clocks, resets, and reboot support to the rest of the kernel.

## Important APIs/data structures
- `struct rockchip_pll_rate_table rk3328_pll_rates[]` and `rk3328_pll_frac_rates[]` define integer and fractional PLL operating points. The fractional table is used by the APLL entry.
- `struct rockchip_cpuclk_rate_table rk3328_cpuclk_rates[]` plus `struct rockchip_cpuclk_reg_data rk3328_cpuclk_data` describe safe core/bus divider programming for `armclk`.
- `PNAME(...)` arrays name parent candidates for muxes. They are referenced by later `PLL`, `MUX`, `COMPOSITE`, `COMPOSITE_FRACMUX`, `MMC`, `FACTOR`, `DIV`, and `GATE` branch definitions.
- `struct rockchip_pll_clock rk3328_pll_clks[]` declares the APLL/DPLL/CPLL/GPLL/NPLL instances, their control register blocks, mode bits, and rate tables.
- `struct rockchip_clk_branch rk3328_clk_branches[]` is the main SoC clock inventory. It covers buses, multimedia, storage, USB3, GMAC, audio, UART, and MMC tuning clocks.
- `rk3328_critical_clocks[]` lists clocks that must not be gated after registration.
- Common framework entry points used here are `rockchip_clk_init()`, `rockchip_clk_find_max_clk_id()`, `rockchip_clk_register_plls()`, `rockchip_clk_register_branches()`, `rockchip_clk_register_armclk()`, `rockchip_clk_protect_critical()`, `rockchip_register_softrst()`, `rockchip_register_restart_notifier()`, and `rockchip_clk_of_add_provider()`.

## Control flow
`rk3328_clk_init()` is wired through `CLK_OF_DECLARE`, so initialization happens during device-tree clock provider setup rather than through a normal platform driver probe.

The function:
1. Maps the CRU MMIO window with `of_iomap()`.
2. Computes the highest clock ID from `rk3328_clk_branches[]` and allocates a provider with `rockchip_clk_init()`.
3. Registers PLLs, then all branch clocks.
4. Marks `rk3328_critical_clocks[]` as protected.
5. Registers `armclk` with RK3328-specific divider transitions from `rk3328_cpuclk_rates[]`.
6. Registers 12 soft-reset banks and a global restart notifier.
7. Publishes the provider with `rockchip_clk_of_add_provider()`.

The ordering matters: PLLs must exist before branch clocks and CPU clocks can resolve their parents, and critical clocks are protected only after branch registration has created them.

## Dependencies
- Linux clock framework headers: `linux/clk-provider.h`.
- OF and MMIO helpers: `linux/of.h`, `linux/of_address.h`.
- Rockchip common clock internals from local `clk.h`.
- Clock IDs from `dt-bindings/clock/rockchip,rk3328-cru.h`.
- GRF status register `RK3328_GRF_SOC_STATUS0`, which is passed to PLL registration for lock/status handling.

## Integration points
- Supplies named clocks to downstream RK3328 drivers through the OF clock provider interface.
- Exposes reset lines via `rockchip_register_softrst()`, so peripheral drivers can use reset-controller APIs.
- Installs restart handling through `rockchip_register_restart_notifier()`, tying CRU global reset logic into system reboot flow.
- The branch table includes MMC sample/drive clocks, USB3 reference/suspend clocks, GMAC sources, display pixel clocks, and audio fractional clocks; those names are the contract used by peripheral device-tree nodes and their drivers.

## Risks
- The branch table is large and register-dense; a wrong bitfield or parent list can silently misclock peripherals.
- `armclk` rate changes depend on the divider table matching hardware sign-off assumptions. Errors here can destabilize CPU frequency transitions.
- Several clocks are flagged `CLK_IGNORE_UNUSED` or declared critical because disabling them can break fabric access, PMU paths, or firmware assumptions.
- Initialization uses `of_iomap()` and manual cleanup only on the `rockchip_clk_init()` failure path. That matches older clock driver style, but it is less robust than devm-managed probe flows.
- Fractional PLL and fractional branch clocks for audio/UART introduce extra rate-programming complexity and are harder to validate than simple integer dividers.

## Test/build signals
- Build signal: the file is a pure SoC clock description built against the Rockchip clock framework and `rockchip,rk3328-cru` dt-binding IDs.
- Runtime signal: successful boot requires `rk3328_clk_init()` to complete, create the provider, and keep critical clocks alive.
- Functional smoke signals come from subsystems named in the branch table: CPU frequency changes, MMC timing calibration, UART baud generation, HDMI/VOP display clocks, USB3 reference clocks, and GMAC operation.
- Failure signals are likely to appear as early boot clock-provider errors (`could not map cru region`, `rockchip clk init failed`) or as peripheral bring-up failures caused by bad parent/rate definitions.
