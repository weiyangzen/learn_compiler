# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt7622.c

## Purpose

This file describes the MediaTek MT7622 pin controller for the Moore pinctrl framework. It maps the SoC's GPIO/pin numbers to names, register fields, mux groups, higher-level functions, external interrupt metadata, and platform-driver registration for the `mediatek,mt7622-pinctrl` device-tree compatible.

## Important APIs/Data Structures

- `MT7622_PIN()` wraps `MTK_PIN()` and assigns each pin a GPIO mode of `1`, an EINT number matching the pin number, and drive group `DRV_GRP0`.
- `mt7622_pin_*_range[]` arrays describe register field layout for mode, direction, input, output, slew rate, Schmitt trigger, pull-up, pull-down, E4/E8 drive controls, TDSEL, and RDSEL.
- `mt7622_reg_cals[]` maps `PINCTRL_PIN_REG_*` indexes to those field arrays through `MTK_RANGE()`.
- `mt7622_pins[]` defines pins 0-102, including audio, SPI, I2C, Ethernet switch/RGMII, NAND/eMMC, PMIC, PCIe reset, PWM, UART, watchdog, and LED pins.
- `mt7622_groups[]` contains 138 `PINCTRL_PIN_GROUP()` entries. Group definitions pair static pin arrays with static mux-value arrays for alternate functions.
- `mt7622_functions[]` exposes 16 logical functions: `antsel`, `emmc`, `eth`, `i2c`, `i2s`, `ir`, `led`, `flash`, `pcie`, `pmic`, `pwm`, `sd`, `spi`, `tdm`, `uart`, and `watchdog`.
- `mt7622_eint_hw` configures seven EINT ports, debounce count 20, and `debounce_time_mt6765`.
- `mt7622_data` is the `struct mtk_pin_soc` handed to the common Moore probe path.

## Control Flow

The file is table-driven. At boot, `arch_initcall(mt7622_pinctrl_init)` registers `mt7622_pinctrl_driver`. Device-tree matching on `mediatek,mt7622-pinctrl` calls `mt7622_pinctrl_probe()`, which delegates to `mtk_moore_pinctrl_probe(pdev, &mt7622_data)`. From there the shared Moore layer consumes the pin descriptors, register calculators, groups, functions, and EINT data.

## Dependencies

The only direct include is `pinctrl-moore.h`, which provides the `MTK_PIN`, `PIN_FIELD`, `PINS_FIELD`, `MTK_RANGE`, `PINCTRL_PIN_GROUP`, `PINCTRL_PIN_FUNCTION`, `struct mtk_pin_soc`, and Moore probe declarations used here. Runtime binding depends on a platform device with the MT7622 compatible and register resources named by `mtk_default_register_base_names`.

## Integration Points

Device-tree pinmux users select one of the exposed function names and a group name from the group arrays. GPIO and pin configuration requests use the register calculators in `mt7622_reg_cals`. Bias and drive operations are integrated through `mtk_pinconf_bias_*` and `mtk_pinconf_drive_*` callbacks in `mt7622_data`. EINT consumers use the pin-to-EINT identity mapping implied by `MT7622_PIN()` and the `mt7622_eint_hw` parameters.

## Risks

This driver relies on exact register offsets and bit positions. A single incorrect `PIN_FIELD` entry can affect unrelated pins because many ranges compress repeated per-pin fields. Several peripherals have overlapping pin choices, so bad group/function membership can make valid device-tree states program the wrong mux mode. `ies_present = false` means input-enable behavior is not represented in the normal IES table path; changing that would require matching hardware support. The `gpio_m = 1` value is also chip-specific and differs from many newer MediaTek pinctrl files.

## Test/Build Signals

There are no in-file self-tests. Build coverage comes from compiling this C file with the MediaTek Moore pinctrl infrastructure and checking that all table symbols referenced by `mt7622_data`, `mt7622_groups`, and `mt7622_functions` resolve. Runtime signals are successful platform-driver binding, pinmux state application from device tree, GPIO direction/input/output operation, pinconf bias/drive changes, and EINT debounce/interrupt behavior on MT7622 hardware.
