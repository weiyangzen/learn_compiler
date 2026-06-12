# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt8516.c

## Purpose

`pinctrl-mt8516.c` is the MT8516 SoC data file for the legacy MediaTek pinctrl framework. It defines the MT8516 pin electrical-control tables and registers a platform driver that delegates all pinctrl, pinmux, GPIO, pinconf, and EINT behavior to `pinctrl-mtk-common.c`.

## Important APIs/data structures

- `mt8516_drv_grp[]` defines the same three current encoding classes used by several legacy MediaTek SoCs: 4-16 mA, 2-8 mA, and 2-16 mA.
- `mt8516_pin_drv[]` maps selected MT8516 pins to drive register offsets, bit positions, and drive group classes.
- `mt8516_spec_pupd[]` enumerates pins whose pull settings use a special same-register PUPD/R1/R0 layout.
- `mt8516_ies_set[]` maps input-enable pin ranges to non-linear register offsets and bit positions.
- `mt8516_smt_set[]` maps Schmitt-trigger control to similarly irregular offsets and bits.
- `mt8516_pinctrl_data` is the `struct mtk_pinctrl_devdata` consumed by the common probe. It supplies pin table pointers, special callbacks, register offsets, mode encoding, and EINT hardware shape.
- `mt8516_pctrl_match` and the local `mtk_pinctrl_driver` expose the compatible `"mediatek,mt8516-pinctrl"`.

## Control flow

At boot, `mtk_pinctrl_init()` registers the MT8516 platform driver through `arch_initcall`. A matching platform device calls `mtk_pctrl_common_probe()`, which receives `mt8516_pinctrl_data`, obtains the pinctrl regmap, constructs one group per pin from `mtk_pins_mt8516`, registers the Linux pinctrl device, attaches a GPIO chip, and initializes EINT if the DT node is an interrupt controller.

Pinmux operations resolve packed DT `pinmux` values into pin numbers and function numbers, validate them against `mtk_pins_mt8516`, and program the mode fields using `pinmux_offset`, `mode_per_reg`, `mode_shf`, and `mode_mask`. Pinconf operations use `mt8516_spec_pupd[]` for special pull pins, fall back to normal pull-enable/pull-select registers for others, use `mt8516_pin_drv[]` plus `mt8516_drv_grp[]` for drive strength, and use the `ies`/`smt` tables for input-enable and Schmitt configuration.

## Dependencies

This file depends on the legacy MediaTek common header for table formats and helper callbacks, and on `pinctrl-mtk-mt8516.h` for the MT8516 pin descriptor array. It also depends on the standard platform driver, OF match, regmap, module, and Linux pinctrl APIs. EINT initialization uses the common MediaTek EINT glue and the debounce-time table referenced in `mt8516_pinctrl_data`.

## Integration points

The main integration point is the OF compatible `"mediatek,mt8516-pinctrl"`. Consumers use standard pinctrl states with MTK packed `pinmux` values and generic pinconf properties. The common layer exposes all pins as single-pin groups, exports the GPIO chip for GPIO consumers, and bridges EINT to GPIO state and muxing callbacks. The EINT declaration advertises 169 AP EINTs but only 64 debounce counters, which matters for interrupt-controller users that request debounce behavior.

## Risks

- `mt8516_pin_drv[]` is sparse: not every pin appears in the drive table. Drive-strength requests for absent pins return unsupported from the common lookup path.
- Some IES and SMT entries share bits across ranges; enabling one pin can change the electrical setting for related pins.
- One Schmitt entry uses offset `0xA900` while surrounding entries use `0xA00`/`0xA10`/`0xA20`/`0xA30`; because this is a table-driven hardware offset, it is a high-value spot for datasheet verification.
- Special PUPD entries must match pins that really have same-register PUPD/R1/R0 layout. Missing entries fall through to the normal pull path and can program the wrong registers.
- `type1_start` and `type1_end` are both 125, so the common dual-regmap selector never chooses the second regmap for this pin set.

## Test/build signals

Build coverage should compile this file together with the legacy MediaTek common pinctrl core and the MT8516 pin table header. Runtime checks should confirm probe of `"mediatek,mt8516-pinctrl"`, pinctrl group/function enumeration, GPIO direction/data, representative mux functions, drive-strength settings for present and absent drive-table pins, normal and special pull configuration, IES/SMT programming across shared groups, and EINT behavior including lines without debounce-counter coverage.
