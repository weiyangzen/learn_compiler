# Research: sources/linux/arch/mips/ath79/clock.c

## Purpose
This file derives and registers ath79 clock trees from SoC PLL registers or device-tree PLL nodes. It covers multiple Atheros/Qualcomm Atheros generations and publishes CPU, DDR, AHB, reference, and MDIO clocks to the common clock framework.

## Important APIs/Data Structures
- Global clock containers: `clks[]` and `clk_data`.
- Registration helpers: `ath79_set_clk()`, `ath79_set_ff_clk()`, and `__ath79_set_clk()`.
- SoC-specific initializers such as `ar71xx_clocks_init()`, `ar724x_clocks_init()`, `ar933x_clocks_init()`, `ar934x_clocks_init()`, `qca953x_clocks_init()`, `qca955x_clocks_init()`, and `qca956x_clocks_init()`.
- Device-tree integration: `ath79_clocks_init_dt()` and the `CLK_OF_DECLARE()` entries.

## Control Flow
When a matching PLL node appears in the device tree, `ath79_clocks_init_dt()` optionally grabs an externally provided reference clock, maps the PLL registers, dispatches to the SoC-compatible-specific initializer, defaults the MDIO clock to the reference clock if still unset, and registers a one-cell clock provider. Each SoC initializer reads bootstrap and PLL configuration registers, derives reference frequency and multiplier/divider values, computes CPU/DDR/AHB rates, and registers those clocks either as fixed-rate or fixed-factor clocks. More complex generations such as AR934x and QCA95xx decode fractional PLL fields and post-dividers before exporting the final rates.

## Dependencies
- Linux common clock framework, device-tree clock/provider APIs, and MMIO accessors.
- SoC register definitions from `ar71xx_regs.h`.
- Shared ath79 reset access helpers and SoC predicates from the wider ath79 platform headers.

## Integration Points
The rest of ath79, including `setup.c`, obtains CPU clock rate via OF clock lookups that depend on the provider registered here. Downstream drivers also consume the exported `cpu`, `ddr`, `ahb`, `ref`, and `mdio` clocks.

## Risks
- PLL decoding differs per SoC generation and is easy to get subtly wrong, especially for fractional modes and local DPLL cases.
- Failure to map PLL registers or register the provider leaves later OF clock consumers without a valid clock source.
- The code assumes a specific device-tree compatible string to initializer mapping.

## Test/Build Signals
- Boot logs from `setup.c` showing a plausible CPU clock are an important runtime check.
- Device-tree systems should expose clock consumers cleanly; missing providers would surface as OF clock lookup failures.
