# Research: sources/linux/drivers/pinctrl/vt8500/pinctrl-wm8850.c

## Purpose
This file provides Wondermedia WM8850 pinctrl data for the shared WMT pinctrl driver. It defines GPIO bank registers, pin descriptors, order-matched group names, OF matching, and the built-in platform driver wrapper.

## Important APIs/Data Structures
`wm8850_banks[]` describes 11 banks with `WMT_PINCTRL_BANK()`. Pin macros assign bank/bit-derived values for external GPIO, wakeup/suspend GPIO, SD card detect, video output/input, SPI0, SD0/SD1/SD2, I2C, UARTs, and PWM pins.

`wm8850_pins[]` names each pin for the Linux pinctrl core. `wm8850_groups[]` is the parallel group-name table and must remain in the same order as the pins array. `wm8850_pinctrl_probe()` allocates and populates `struct wmt_pinctrl_data` before calling `wmt_pinctrl_probe()`.

## Control Flow
The platform driver matches `wm,wm8850-pinctrl`. Probe is data setup only: allocate wrapper, attach static arrays and counts, then invoke the shared WMT implementation. `builtin_platform_driver()` registers the driver during built-in platform-driver initialization.

## Dependencies
The file depends on standard Linux pinctrl/platform headers and the local WMT header. It relies on Kconfig to build the shared common object through `PINCTRL_WMT`.

## Integration Points
Device-tree binding uses `wm,wm8850-pinctrl`. Board pinctrl states reference group names for display/video, SD, SPI, I2C, UART, PWM, external GPIO, wakeup, and suspend GPIO signals.

## Risks
The table is order-sensitive in two dimensions: bank order determines pin numbers, and group order must match `wm8850_pins[]`. The WM8850 differs from WM8750 by omitting some UART/SD/SPI chip-select groups and adding suspend GPIO coverage, so copying table entries between these files can create subtle board-level regressions.

## Test/Build Signals
Build checks should compile `pinctrl-wm8850.o` together with `pinctrl-wmt.o`. Runtime checks should verify binding as `pinctrl-wm8850`, matching pin/group counts, expected external GPIO numbering, and availability of the WM8850-specific SD, UART, PWM, video, wakeup, and suspend GPIO group set.
