# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt76x8.c

## Purpose

This file provides the MT76x8/Ralink pinmux driver using the older `pinctrl-mtmips` helper rather than the MediaTek Moore framework. It defines GPIO mode register bit positions, mux groups, alternate function choices, platform-device matching, and initcall registration for MT76x8-compatible pinctrl hardware.

## Important APIs/Data Structures

- `MT76X8_GPIO_MODE_*` constants name bit positions in the SoC GPIO mode register. Most mux groups use the two-bit `MT76X8_GPIO_MODE_MASK`.
- `struct mtmips_pmx_func` arrays describe available functions for each group through `FUNC(name, value, pin_start, pin_count)`.
- `struct mtmips_pmx_group mt76x8_pinmux_data[]` combines those function arrays with register masks and shifts through `GRP()` and `GRP_G()`.
- Groups cover PWM, UART0/1/2, I2C, reference clock, PCIe reset, watchdog, SPI, SD mode, I2S/PCM/antenna, SPI chip-select, SPI slave, GPIO/refclk/PCIe sharing, and Ethernet LED anode/cathode pins.
- `mt76x8_pinctrl_match[]` supports `ralink,mt76x8-pinctrl`, `ralink,mt7620-pinctrl`, and `ralink,rt2880-pinmux`.

## Control Flow

`core_initcall_sync(mt76x8_pinctrl_init)` registers `mt76x8_pinctrl_driver`. On a compatible platform device, `mt76x8_pinctrl_probe()` calls `mtmips_pinctrl_init(pdev, mt76x8_pinmux_data)`. The helper then interprets the group table and programs mux bits according to requested pinctrl states.

## Dependencies

The file directly includes Linux module, platform-device, and OF headers plus `pinctrl-mtmips.h`. It depends on the MIPS/Ralink helper macros `FUNC`, `GRP`, `GRP_G`, the `mtmips_pmx_func` and `mtmips_pmx_group` data structures, and `mtmips_pinctrl_init()`.

## Integration Points

Device-tree pinctrl states reference group/function names from `mt76x8_pinmux_data[]`. The platform match table lets this single file serve MT76x8, MT7620, and RT2880-style pinmux compatibles. `MODULE_DEVICE_TABLE(of, mt76x8_pinctrl_match)` exposes the OF match data for module alias generation, even though registration is performed through an initcall here.

## Risks

This driver programs shared GPIO mode bits, not per-pin register calculators. A wrong shift or mask can reassign an entire function group. Several groups expose alternate functions on the same pins, such as SDXC/JTAG/UTIF choices or UART/PWM sharing, so board pinctrl states must select the exact intended function string. The broad compatible list increases reuse but also increases risk if one compatible's bit layout diverges from the table.

## Test/Build Signals

There are no local tests. Build coverage requires the mtmips pinctrl helper symbols and macros to compile. Runtime validation is successful binding for each compatible, correct group/function selection through device tree, and visible mux behavior for UART, SPI, I2C, PWM, SD, watchdog, reference clock, PCIe reset, and switch LED pins.
