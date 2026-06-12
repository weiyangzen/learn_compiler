# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun9i-a80-de.c

## Purpose
This file models the dedicated Display Engine CCU block on the Allwinner A80. It exposes DE functional clocks, DRAM gates, bus gates, clock dividers, and reset lines for display-engine subblocks.

## Important APIs/Data Structures
- Gate instances cover FE/BE/DEU/DRC/merge engines plus bus and DRAM access clocks.
- `fe0_div_clk` through `be2_div_clk` are simple `M` dividers derived from the `de` parent clock.
- `sun9i_a80_de_clks[]`, `sun9i_a80_de_hw_clks`, and `sun9i_a80_de_resets[]` define the exported clock/reset inventory.
- `sun9i_a80_de_clk_desc` feeds the generic CCU probe path.

## Control Flow
- Static declarations describe each register bit and divider field.
- `sun9i_a80_de_clk_probe()` maps registers, acquires the external `"bus"` clock and an exclusive reset control, enables the bus clock, deasserts reset, then registers the CCU with `devm_sunxi_ccu_probe()`.
- On failure, probe reasserts reset and disables the bus clock.

## Dependencies
- Linux `clk`, `reset`, platform, and MMIO APIs.
- Local CCU gate/divider/reset/common helpers.
- Clock/reset IDs from `ccu-sun9i-a80-de.h`.

## Integration Points
- Matches `allwinner,sun9i-a80-de-clks`.
- Integrates with a parent bus clock supplied by another provider and with a reset line controlling register accessibility.
- Publishes DE-local clocks and resets to the rest of the display stack.

## Risks
- Register access is impossible until the external bus clock is enabled and reset is deasserted; probe ordering matters.
- Cleanup is asymmetric if later runtime users manipulate the bus/reset state outside this driver’s expectations.
- The clock tree is mostly gates plus fixed dividers, so wrong parent assumptions propagate directly to all display-engine clients.

## Test/Build Signals
- Build signal is successful module compilation against CCU helpers and reset APIs.
- Runtime signals are successful probe, no bus/reset acquisition errors, and working DE subblocks after registration.
- Failure modes are explicit `dev_err_probe()` messages for missing bus clock or reset control.
