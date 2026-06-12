# Research: sources/linux/drivers/clk/microchip/clk-pic32mzda.c

## Purpose
This file assembles the PIC32MZDA clock tree using the reusable primitives from `clk-core.c`. It defines the SoC-specific fixed clocks, register offsets, parent maps, critical clock policy, and failsafe-clock-monitor handling, then publishes the resulting clocks as an OF onecell provider.

## Important APIs/Data Structures
Static descriptor arrays `ref_clks[]`, `periph_clocks[]`, `sys_mux_clk`, `sys_pll`, and `sosc_clk` encode the PIC32MZDA-specific register map and parent topology. `struct pic32mzda_clk_data` owns the instantiated clocks, the shared `pic32_clk_common`, the onecell provider state, and an NMI notifier for clock-failure reporting. The macros `DECLARE_PERIPHERAL_CLOCK` and `DECLARE_REFO_CLOCK` reduce repetitive descriptor boilerplate.

## Control Flow
`pic32mzda_clk_probe()` maps the controller MMIO region, initializes the common lock/state, registers several fixed-rate sources, optionally instantiates the secondary oscillator if DT requests it, creates the FRC divider and PLL input mux, then builds the system PLL and system clock through the `clk-core` helpers. It loops through PBCLK and REFO descriptors to register each derived clock, exports all non-error clocks via `clkdev`, registers the onecell provider, force-enables a small critical-clock list, and finally installs an NMI notifier that reports failsafe clock monitor events.

## Dependencies
It depends on the generic clock framework, OF/platform helpers, `clk-core.h`, the PIC32 DT binding header, and architecture-specific NMI notifier support from `asm/traps.h`. The actual clock operations come from `clk-core.c`.

## Integration Points
The driver binds `microchip,pic32mzda-clk` DT nodes, registers clocks under names such as `sys_clk`, `sys_pll`, `pb*_clk`, and `refo*_clk`, and publishes them through both OF and `clkdev`. The optional `microchip,pic32mzda-sosc` property changes whether the external secondary oscillator exists. Downstream peripheral drivers rely on the DT binding IDs and the clock names exported here.

## Risks
This file mixes fixed-rate clocks, muxes, divider clocks, and helper-created complex clocks, so naming or parent-map mistakes would ripple into the whole SoC. The failsafe monitor only reports errors and leaves recovery as TODO, which means clock-source failures remain largely diagnostic. Force-enabling critical clocks is necessary for stability but also means configuration mistakes can be masked until a consumer depends on a supposedly optional branch.

## Test/Build Signals
Build success requires both the PIC32 common core and the architecture-specific PIC32MZDA configuration. Runtime validation should confirm provider registration, expected fixed and derived rates, correct critical-clock enablement for `PB2CLK` and `PB7CLK`, and working REFO/system-clock transitions. The NMI notifier path can be observed only under real fault conditions or targeted fault injection.
