# Research: sources/linux/drivers/clk/pxa/clk-pxa25x.c

## Purpose
Implements PXA25x clock registration, including fixed roots, CPU/core/run/memory clocks, CKEN peripheral clocks, dummy compatibility clocks, and CPU PLL rate-switch support.

## Important APIs/Data Structures
- Multiplier tables `L_clk_mult[]`, `M_clk_mult[]`, and `N2_clk_mult[]` decode CCCR fields into real frequencies.
- `pxa25x_clocks[]` is the SoC-specific `desc_clk_cken` inventory for MMC, I2C, USB, UART, I2S, SSP, PWM, LCD, and MEMC clocks.
- `pxa25x_freqs[]` defines the supported CPU PLL operating points consumed by `pxa2xx_determine_rate()` and `pxa2xx_cpll_change()`.
- Composite helper-generated clocks implement `memory`, `core`, `run`, and `cpll`.
- `pxa25x_dummy_clocks_init()` registers several fixed-factor compatibility aliases for GPIO, RTC, and IR users.

## Control Flow
`pxa25x_clocks_init()` stores the register base, registers the fixed roots and CPU-related clocks, adds dummy aliases, then delegates CKEN clock registration to `clk_pxa_cken_init()`. The DT entry point uses a fixed `ioremap()` of the clock block and then publishes the one-cell provider through the common helper.

## Dependencies
Depends on the shared PXA helper layer, PXA SMEMC access for SDRAM-refresh adjustments, coprocessor clock-control instructions, and legacy clkdev names expected by older PXA25x drivers.

## Integration Points
Bridges the PXA25x hardware registers to both DT consumers and legacy clkdev lookups such as UART, SSP, RTC, GPIO, and framebuffer aliases. CPU frequency changes flow through the common PXA2xx helper sequence.

## Risks
The DT init path hardcodes `ioremap(0x41300000, 0x10)`, so it assumes the classic register layout rather than discovering it from DT resources. The file still carries several legacy dummy clocks for compatibility; removing or renaming them can break old drivers even if the main provider remains correct.

## Test/Build Signals
Build coverage is `CONFIG_PXA25x`. Runtime validation should include correct `core`/`run`/`cpll` rates, working CKEN-controlled peripherals, functioning clkdev aliases, and safe transitions across the small supported CPU-frequency table.
