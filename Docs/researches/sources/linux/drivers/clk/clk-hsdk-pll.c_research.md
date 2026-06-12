# Research: sources/linux/drivers/clk/clk-hsdk-pll.c

## Purpose
Implements Synopsys HSDK PLL clocks with predefined supported rates. It supports both an early core PLL path needed before full driver probing and later platform-driven registration for general-purpose and HDMI PLL instances.

## Important APIs/data structures
- `struct hsdk_pll_cfg`: discrete supported rate table entries.
- `struct hsdk_pll_clk`: runtime clock object with common registers, optional special registers, device match data, and `clk_hw`.
- `struct hsdk_pll_devdata`: selects the rate table and the chip-specific rate-application callback.
- Static rate tables:
  `asdt_pll_cfg[]` and `hdmi_pll_cfg[]`.
- Callbacks:
  `hsdk_pll_core_update_rate()` and `hsdk_pll_comm_update_rate()`.

## Control flow
- `hsdk_pll_recalc_rate()` reads the PLL control register, returns parent rate in bypass, zero in powerdown, or computes the output from idiv/fbdiv/odiv fields.
- `hsdk_pll_determine_rate()` does nearest-match selection from the static supported-rate table.
- `hsdk_pll_set_rate()` looks up the exact requested rate in the same table and dispatches to the instance-specific update callback.
- `hsdk_pll_comm_update_rate()` writes the chosen configuration, waits `HSDK_PLL_MAX_LOCK_TIME`, then validates lock and error bits.
- `hsdk_pll_core_update_rate()` additionally adjusts the interface-clock divider around the 500 MHz threshold using `spec_regs`.
- `hsdk_pll_clk_probe()` is the normal platform-driver path for GP/HDMI PLLs.
- `of_hsdk_pll_clk_setup()` is the early registration path for the core PLL and maps both common and special register regions directly from DT.

## Dependencies
- Common clock framework.
- MMIO access and microsecond delay helpers.
- Device-tree match data and early `CLK_OF_DECLARE`.

## Integration points
- OF match data chooses between shared ASDT tables and HDMI-specific tables.
- Early core PLL registration is separate because ARC timers depend on it before normal probing.
- Consumers see a standard single-parent clock provider with discrete supported rates.

## Risks
- Rate changes are table-driven only; unsupported exact requests fail even if hardware could theoretically synthesize them.
- Lock waiting is time-based and shallow; after `udelay(100)` the code either succeeds or errors with no retry/backoff.
- Early path manually allocates/maps resources and has a bespoke cleanup path, unlike the devm probe path.
- Core-PLL interface-divider sequencing is hardware-specific and easy to break if thresholds or register assumptions change.

## Test/build signals
- Built-in platform driver plus early `CLK_OF_DECLARE` show this is part of boot-time clock bring-up.
- No local tests; validation signal comes from explicit supported-rate tables and direct lock/error checks.
