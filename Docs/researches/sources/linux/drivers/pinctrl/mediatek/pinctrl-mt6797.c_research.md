# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt6797.c

## Purpose

This file provides a compact MediaTek MT6797 pin controller integration for the shared Paris pinctrl driver. Unlike the larger Mediatek SoC files, it only describes the GPIO mux, direction, input, and output register fields; it does not provide SoC-specific pull, drive, Schmitt, or EINT metadata in this source file.

## Important APIs/Data Structures

- `mt6797_pin_mode_range[]` maps pin mux mode fields for pins 0-261 at offset `0x300`, 4 bits per pin.
- `mt6797_pin_dir_range[]` maps direction fields for pins 0-261 at offset `0x0`, 1 bit per pin.
- `mt6797_pin_di_range[]` maps input data fields for pins 0-261 at offset `0x200`.
- `mt6797_pin_do_range[]` maps output data fields for pins 0-261 at offset `0x100`.
- `mt6797_reg_cals[]` exposes only `MODE`, `DIR`, `DI`, and `DO` through `MTK_RANGE()`.
- `mt6797_pinctrl_register_base_names[]` lists five expected bases: `gpio`, `iocfgl`, `iocfgb`, `iocfgr`, and `iocfgt`.
- `mt6797_data` references `mtk_pins_mt6797`, sets every pin as its own group count, sets GPIO mux mode to 0, and provides the register base-name metadata.

## Control Flow

`arch_initcall(mt6797_pinctrl_init)` registers the platform driver. The `mediatek,mt6797-pinctrl` match passes `mt6797_data` into `mtk_paris_pinctrl_probe`. The common Paris code uses the basic register calculators to service GPIO and mux requests against the mapped GPIO base and registers pin descriptors from `mtk_pins_mt6797`.

## Dependencies

The file includes `pinctrl-mtk-mt6797.h` and `pinctrl-paris.h`. It relies on the common MediaTek macros `PIN_FIELD`, `MTK_RANGE`, and the Paris probe function. Platform driver and OF matching declarations are used through headers included by the shared pinctrl headers or build context.

## Integration Points

The only OF compatible is `mediatek,mt6797-pinctrl`. Device-tree register resources must match the five base names if the common driver expects named bases for this SoC. The pin descriptors and function definitions live in `pinctrl-mtk-mt6797.h`, while this file supplies the register field mapping needed by the common driver.

## Risks

The limited `reg_cals` surface means pinconf features not listed here are unavailable from this SoC descriptor unless supplied elsewhere. Consumers expecting pull, drive, Schmitt, or EINT behavior from the pinctrl node would not find backing tables in this file. The mode/direction/value tables cover 262 pins, so the pin header and hardware manual must agree on that numbering. Incorrect base names can still break probe or later register access even though only the GPIO-style tables are populated.

## Test/Build Signals

Build signals include successful compilation and platform-driver registration. Runtime signals include successful probe for `mt6797-pinctrl`, visible registration of all `mtk_pins_mt6797` pins/groups, and working GPIO direction, input, output, and mux-mode changes. Pinconf tests should confirm unsupported operations fail cleanly rather than programming undefined registers.
