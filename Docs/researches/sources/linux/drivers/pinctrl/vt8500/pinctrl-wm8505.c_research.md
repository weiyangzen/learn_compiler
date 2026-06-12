# Research: sources/linux/drivers/pinctrl/vt8500/pinctrl-wm8505.c

## Purpose
This file contains Wondermedia WM8505 pinctrl data. It supplies bank register layouts, pin numbers, pin descriptors, group names, and a platform-driver probe that registers the data through the shared WMT pinctrl core.

## Important APIs/Data Structures
`wm8505_banks[]` defines 11 GPIO banks. The same source comment contract as the other WMT data files applies: external GPIOs must stay in bank 0 and bank order must not be changed.

`WMT_PIN_*` macros define symbolic pin numbers by bank and bit. `wm8505_pins[]` maps those numbers to names for external GPIO, wakeup/suspend GPIO, SD/MMC, video input/output, NOR flash address/data, AC97, serial flash, SPI, UART, and I2C. `wm8505_groups[]` is the order-matched list of group names consumed by the shared core.

`wm8505_pinctrl_probe()` allocates `struct wmt_pinctrl_data`, sets banks, pins, groups, and counts, then calls `wmt_pinctrl_probe()`.

## Control Flow
The platform driver matches `wm,wm8505-pinctrl`. On probe, it prepares the static data in a devm-allocated wrapper and transfers control to the WMT common implementation. `builtin_platform_driver()` registers the driver as built-in.

## Dependencies
The file depends on Linux pinctrl/platform allocation headers and the local WMT header. Its object depends on the common WMT implementation being built by `CONFIG_PINCTRL_WMT`.

## Integration Points
Device-tree nodes bind via `wm,wm8505-pinctrl`. Group names in `wm8505_groups[]` are the names board pinctrl states can reference, and they correspond one-to-one with the pin descriptor ordering.

## Risks
Ordering is the dominant risk. Reordering banks changes pin numbers; reordering `wm8505_groups[]` independently of `wm8505_pins[]` maps names to the wrong pins. Several banks include legacy buses with many adjacent pins, such as NOR and video, so a wrong bank offset can impact many pins at once.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_PINCTRL_WM8505` and link resolution to `wmt_pinctrl_probe()`. Runtime checks should confirm the driver binds as `pinctrl-wm8505`, pin/group counts align, and representative SD/MMC, NOR, video, UART, SPI, and I2C groups are exposed.
