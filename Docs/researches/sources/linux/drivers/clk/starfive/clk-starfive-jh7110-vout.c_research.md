# Research: sources/linux/drivers/clk/starfive/clk-starfive-jh7110-vout.c

## Purpose
This file implements the JH7110 video-output clock controller for display, DSI, MIPI TX, and HDMI-facing clocks, with runtime PM and shared-reset coordination for the VOUT power domain.

## Important APIs/Data Structures
`jh7110_voutclk_data[]` is the local clock topology. `jh7110_vout_top_clks[]` lists required upstream clocks acquired in bulk. Runtime state combines `struct jh71x0_clk_priv` with `struct jh7110_top_sysclk`, and reset setup is handled by `jh7110_vout_top_rst_init()`.

## Control Flow
Probe allocates state, maps registers, bulk-gets top clocks, enables runtime PM with `pm_runtime_resume_and_get()`, deasserts the shared top reset, registers each local clock with parent resolution across internal and external IDs, publishes the OF provider, and registers the `rst-vo` auxiliary reset device. Suspend and resume disable or re-enable the bulk top clocks.

## Dependencies
It depends on the JH71X0 helper layer, JH7110 helper header, PM runtime, reset controls, and the JH7110 CRG binding header.

## Integration Points
The compatible is `starfive,jh7110-voutcrg`. The driver consumes top clocks from SYSCRG, exposes local VOUT clocks to downstream display blocks, and publishes the associated reset controller through `jh7110_reset_controller_register(..., "rst-vo", 4)`.

## Risks
As with the ISP driver, domain power, top clocks, and reset release must be sequenced correctly before local register access. The clock tree also mixes locally divided pixels with externally supplied HDMI pixel and audio clocks, so parent ordering matters for display correctness.

## Test/Build Signals
Useful signals are successful runtime-PM bring-up, bulk clock acquisition, reset release, provider registration, and clean suspend/resume transitions. Functional checks should focus on pixel-clock source selection and HDMI/DSI clock propagation.
