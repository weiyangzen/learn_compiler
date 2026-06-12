# Research: sources/linux/drivers/clk/clk-highbank.c

## Purpose
Implements Calxeda Highbank clock providers declared directly from DT for PLL, A9 peripheral/bus, and eMMC/peripheral clocks. The driver mixes programmable PLL control with simple read-only derived clocks.

## Important APIs/data structures
- `struct hb_clk`: `clk_hw` plus mapped register pointer.
- Operation sets:
  `clk_pll_ops`, `a9periphclk_ops`, `a9bclk_ops`, and `periclk_ops`.
- Registration helpers:
  `hb_clk_init()` and DT entry points `hb_pll_init()`, `hb_a9periph_init()`, `hb_a9bus_init()`, `hb_emmc_init()`.

## Control flow
- `hb_clk_init()` reads the local register offset from DT, maps the shared system-register block via the `"calxeda,hb-sregs"` node, derives name and parent, registers the clock, and adds a simple provider.
- PLL clocks:
  `clk_pll_prepare()` releases reset and busy-waits for two lock bits,
  `clk_pll_unprepare()` reasserts reset,
  `clk_pll_enable()` / `disable()` toggle external enable,
  `clk_pll_recalc_rate()` decodes divisor fields or returns parent rate in bypass mode,
  and `clk_pll_set_rate()` writes synthesized divider values after `clk_pll_calc()`.
- A9 peripheral and bus clocks are read-only derived rates based on a shared register's divider fields.
- Peripheral/eMMC clocks decode a divide-by-even register, can determine a nearest supported rate, and program the divider in `clk_periclk_set_rate()`.

## Dependencies
- Common clock framework.
- Raw MMIO and DT address helpers.
- No platform driver; registration is entirely DT-declared via `CLK_OF_DECLARE`.

## Integration points
- Exposes several independent clock node types directly from DT compatible strings.
- Depends on a separate system-register node for MMIO base mapping.
- Marks the A9 bus clock as critical to keep core interconnect alive.

## Risks
- PLL lock waits are unbounded busy loops.
- `BUG_ON(!hb_clk->reg)` will hard-stop boot on mapping failures.
- No unregister path exists for the early DT clocks, so failed partial init leaves manually managed allocations/mappings.
- Divider math assumes hardware encoding and even-divider rules exactly match the documented register format.

## Test/build signals
- Early-boot DT registration via `CLK_OF_DECLARE` suggests this code is required before ordinary driver probe.
- No dedicated test coverage is present; signal is mainly the narrow, formula-based implementation.
