# Research: sources/linux/drivers/clk/pxa/clk-pxa27x.c

## Purpose
Registers the PXA27x clock tree, which is more complex than PXA25x because it models forced-oscillator modes, system-bus and LCD base clocks, more CKEN peripherals, and a richer CPU frequency table.

## Important APIs/Data Structures
- `pxa27x_clocks[]` is the SoC-specific CKEN descriptor table spanning UARTs, I2S, I2C, USB, MMC, FICP, OHCI, SSPs, PWM, AC97, keypad, LCD, camera, and MEMC.
- `pxa27x_freqs[]` describes the supported CPU PLL operating points for `cpll`.
- Helper-generated composites provide `cpll`, `core`, `run`, `system_bus`, `memory`, and `lcd_base`.
- `pxa27x_is_ppll_disabled()` and the various `*_get_parent()` functions model cases where hardware forces clocks back to the 13 MHz oscillator path.
- `pxa27x_dummy_clocks_init()` adds legacy aliases for GPIO, RTC, and the infrared UART clock.

## Control Flow
`pxa27x_clocks_init()` records the register base, registers fixed oscillators and derived roots, creates the system-bus, memory, and LCD-base composites, adds dummy aliases, and then registers all CKEN clocks through the common helper. The DT hook again uses a fixed `ioremap()` and then exposes the resulting `onecell_data`.

## Dependencies
Depends on `clk-pxa.c` for CKEN and frequency-switch machinery, PXA SMEMC refresh tuning, coprocessor clock-control bits, and the PXA27x-specific register definitions in `clk-pxa2xx.h`.

## Integration Points
Serves both DT and legacy clkdev consumers on PXA27x. Many peripheral clocks derive from `system_bus`, `lcd_base`, or the power-state-dependent PPLL path, so this file is central to timer, display, multimedia, and USB timing behavior.

## Risks
Several clocks expose read-only parent selection that depends on live hardware state such as oscillator-forced mode or disabled PPLL, so consumer-visible rates can change outside explicit CCF parent switches. Like the PXA25x path, the DT init sequence assumes a fixed register physical address and keeps legacy alias clocks for compatibility.

## Test/Build Signals
Build coverage is `CONFIG_PXA27x`. Runtime validation should include correct handling of oscillator-forced versus PLL-driven modes, sane `system_bus`/`memory`/`lcd_base` rates, working CKEN peripherals, and successful CPU frequency changes across the supported operating-point table.
