# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt6765.c

## Purpose

This file provides the MediaTek MT6765 pin controller description for the Linux pinctrl subsystem. It is a data-heavy SoC integration file: it maps MT6765 GPIO/pin configuration operations onto the register offsets, bit positions, and IO configuration register banks consumed by the shared MediaTek Paris pinctrl driver.

## Important APIs/Data Structures

- `PIN_FIELD_BASE()` and `PINS_FIELD_BASE()` wrap `PIN_FIELD_CALC()` with a 32-bit register width and encode the MT6765 register-bank index used for IOCFG access.
- `mt6765_pin_*_range[]` arrays define `struct mtk_pin_field_calc` tables for mode, direction, input, output, Schmitt trigger, pull-up/down, transmit/receive select, drive strength, PUPD/R0/R1, and input-enable state.
- `mt6765_reg_cals[PINCTRL_PIN_REG_MAX]` binds each `PINCTRL_PIN_REG_*` operation to the corresponding range table through `MTK_RANGE()`.
- `mt6765_pinctrl_register_base_names[]` names eight IOCFG register bases, `iocfg0` through `iocfg7`, matching the `_i_base` values in the range tables.
- `mt6765_eint_hw` describes the external interrupt controller metadata: 6 ports, AP interrupt count 160, debounce count 13, and `debounce_time_mt6765`.
- `mt6765_data` is the main `struct mtk_pin_soc` passed to the common Paris driver. It references `mtk_pins_mt6765`, EINT hardware, base names, and combo bias/drive/advanced-pull helper callbacks.

## Control Flow

At boot, `arch_initcall(mt6765_pinctrl_init)` registers `mt6765_pinctrl_driver`. Device-tree matching on `mediatek,mt6765-pinctrl` attaches `mt6765_data` to the platform device. The shared `mtk_paris_pinctrl_probe` then consumes the SoC data, maps the named register bases, registers pins/groups from `mtk_pins_mt6765`, and services later pinmux/pinconf/GPIO/EINT requests by looking up the relevant `mt6765_reg_cals` range.

## Dependencies

The file depends on Linux module/platform-driver infrastructure through `<linux/module.h>`, MT6765 pin definitions from `pinctrl-mtk-mt6765.h`, and the shared MediaTek Paris implementation from `pinctrl-paris.h`. It also depends on common helpers and constants exposed by the Mediatek pinctrl core, including `PIN_FIELD_CALC`, `PIN_FIELD`, `MTK_RANGE`, `mtk_pinconf_bias_set_combo`, `mtk_pinconf_drive_set_raw`, and `mtk_pinconf_adv_pull_set`.

## Integration Points

The device-tree compatible string is `mediatek,mt6765-pinctrl`. Board DTS files must provide the eight named IO register bases in the same order as `mt6765_pinctrl_register_base_names[]`. The pin list and group count come from `mtk_pins_mt6765`, so this source file must stay consistent with the generated/static pin header. The EINT data integrates MT6765 GPIO pins with the common MediaTek external interrupt path.

## Risks

The main risk is incorrect pin-to-register mapping: the range tables are large and encode per-pin bank, offset, and bit positions by hand. A wrong `_i_base`, start bit, or grouped-vs-per-pin macro choice can make a pin configuration silently affect the wrong hardware field. Another risk is drift between `mtk_pins_mt6765`, the 0-202 GPIO register coverage, and shorter specialized configuration ranges. Device-tree base-name ordering is also critical because the driver indexes bases numerically rather than by repeated string lookup at each range entry.

## Test/Build Signals

Useful build signals are successful compilation of the MT6765 pinctrl object with the shared Paris driver and no missing `PINCTRL_PIN_REG_*` or helper symbols. Runtime signals include successful probe for `mt6765-pinctrl`, clean mapping of all eight IOCFG bases, visible GPIO/pinctrl registration, and successful pinconf operations for pull, drive, Schmitt, input-enable, and EINT debounce paths.
