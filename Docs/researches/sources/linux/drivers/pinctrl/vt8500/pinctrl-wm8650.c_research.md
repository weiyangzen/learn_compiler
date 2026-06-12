# Research: sources/linux/drivers/pinctrl/vt8500/pinctrl-wm8650.c

## Purpose
This file supplies Wondermedia WM8650 pinctrl data for the shared WMT pinctrl driver. It declares bank register offsets, pins, group names, OF matching, and the probe wrapper.

## Important APIs/Data Structures
`wm8650_banks[]` defines eight banks using `WMT_PINCTRL_BANK()`. Unlike older layouts, each bank entry includes control and pull register offsets in addition to direction/data/input/output offsets.

`WMT_PIN_*` macros assign bank/bit-derived pin numbers. `wm8650_pins[]` names external GPIO, wakeup/suspend GPIO, SD card detect, video output/input, I2C, SPI0, SD0/SD1, UARTs, keypad rows/columns, and SD1 control pins. `wm8650_groups[]` is the order-matched group name table.

`wm8650_pinctrl_probe()` fills `struct wmt_pinctrl_data` and delegates to `wmt_pinctrl_probe()`.

## Control Flow
The built-in platform driver matches `wm,wm8650-pinctrl`. Probe allocates the data wrapper, sets the static array pointers and counts, and invokes the WMT common core. The common core performs actual pinctrl registration and register operations.

## Dependencies
The file depends on standard Linux platform/pinctrl allocation headers and on `pinctrl-wmt.h`. Its build depends on `PINCTRL_WM8650` selecting `PINCTRL_WMT` through Kconfig.

## Integration Points
Device tree binds through `wm,wm8650-pinctrl`. The exposed group names provide board-level pinctrl names for display, SD, UART, SPI, I2C, keypad, and GPIO signals.

## Risks
The bank order cannot be changed without changing Linux pin numbering. `wm8650_groups[]` must remain synchronized with `wm8650_pins[]`. Bank register offsets are handwritten hardware constants; a mistake affects every pin in that bank. The common core behavior is not in this file, so validation must include integration with `pinctrl-wmt.o`.

## Test/Build Signals
Build checks should enable `CONFIG_PINCTRL_WM8650` and ensure the common WMT object is included. Runtime checks should verify binding to `pinctrl-wm8650`, dense matching pin/group tables, and correct availability of SD0/SD1, video, UART, keypad, SPI, and I2C groups.
