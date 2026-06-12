# Research: sources/linux/drivers/pinctrl/vt8500/pinctrl-wm8750.c

## Purpose
This file is the Wondermedia WM8750 SoC pinctrl data provider. It declares bank register offsets, a large pin descriptor table, matching group names, and a platform driver that delegates to the WMT common pinctrl implementation.

## Important APIs/Data Structures
`wm8750_banks[]` contains 11 bank register descriptions initialized with `WMT_PINCTRL_BANK()`. `WMT_PIN_*` macros define bank/bit pin numbers for external GPIO, wakeup, SD, video, SPI, I2C, UART, SD2, SD1, chip-select, and PWM pins.

`wm8750_pins[]` maps these numeric pins to pinctrl names. `wm8750_groups[]` is the parallel group name array; the file explicitly notes that its order must match the pin list. Probe populates `struct wmt_pinctrl_data` with bank, pin, and group arrays and calls `wmt_pinctrl_probe()`.

## Control Flow
The built-in platform driver matches `wm,wm8750-pinctrl`. Probe allocates the WMT data wrapper, fills array pointers and counts from static tables, and hands off to the common WMT core for registration and runtime control.

## Dependencies
The file depends on Linux IO/init/pinctrl/platform/slab headers and `pinctrl-wmt.h`. It depends on `CONFIG_PINCTRL_WM8750` selecting the shared `CONFIG_PINCTRL_WMT` implementation.

## Integration Points
Device tree binds through `wm,wm8750-pinctrl`. Board pinctrl states consume group names such as SD0/SD1/SD2 signals, UARTs, SPI0 pins and extra chip selects, I2C buses, display/video pins, and PWM outputs.

## Risks
The source comments warn that bank ordering affects pin numbering. The group table also has a positional dependency on the pin table. The WM8750 pin set includes multiple SD controllers and SPI chip-select variants, so name/order mistakes can be difficult to detect until a board uses the affected bus.

## Test/Build Signals
Build checks should compile this file with `CONFIG_PINCTRL_WM8750` and link with WMT common support. Runtime signals include binding as `pinctrl-wm8750`, aligned pin/group counts, stable external GPIO numbering, and successful exposure of SD, UART, SPI, I2C, PWM, and display groups.
