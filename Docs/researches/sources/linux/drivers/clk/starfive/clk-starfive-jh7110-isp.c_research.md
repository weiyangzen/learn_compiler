# Research: sources/linux/drivers/clk/starfive/clk-starfive-jh7110-isp.c

## Purpose
This file implements the JH7110 ISP-domain clock controller, including VIN and MIPI-related clocks, and coordinates those clocks with runtime PM and shared reset handling for the powered ISP block.

## Important APIs/Data Structures
`jh7110_ispclk_data[]` holds the local clock topology. `jh7110_isp_top_clks[]` lists required upstream top clocks acquired in bulk. Runtime state uses `struct jh71x0_clk_priv` and `struct jh7110_top_sysclk`. Reset setup is handled by `jh7110_isp_top_rst_init()`.

## Control Flow
Probe allocates clock state plus a `jh7110_top_sysclk` wrapper, maps registers, bulk-gets top clocks, enables runtime PM, powers the domain with `pm_runtime_get_sync()`, deasserts shared top resets, registers each local clock, installs the OF provider, and registers the `rst-isp` auxiliary reset device. Suspend/resume simply disable or enable the bulk top clocks.

## Dependencies
It depends on the JH71X0 shared clock helper, JH7110 reset helper declarations, PM runtime, reset controls, and the JH7110 CRG binding header.

## Integration Points
The compatible is `starfive,jh7110-ispcrg`. The file integrates with PM domains through runtime PM, with shared resets via `devm_reset_control_array_get_shared()`, and with the reset controller infrastructure through `jh7110_reset_controller_register(..., "rst-isp", 3)`.

## Risks
Probe sequencing is sensitive: power, top-clock enablement, and reset deassertion must happen before local register programming. Error paths call `pm_runtime_put_sync()` and disable runtime PM, so partial initialization bugs can show up only under failed probe or resume cases.

## Test/Build Signals
Signals include successful runtime-PM bring-up, bulk clock acquisition, reset deassertion, provider registration, and correct suspend/resume behavior. Validation should focus on whether VIN/MIPI clocks survive PM transitions and whether reset publication appears after the clock provider.
