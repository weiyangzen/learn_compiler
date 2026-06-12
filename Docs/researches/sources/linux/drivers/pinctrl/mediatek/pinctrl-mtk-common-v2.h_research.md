# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-common-v2.h

## Purpose

`pinctrl-mtk-common-v2.h` defines the public data model for newer MediaTek pinctrl drivers and their shared implementation. It gives SoC files the macros and structures used to describe register fields, pins, functions, EINT metadata, pull-resistance mappings, and helper callbacks, and it declares the common-v2 functions exported by `pinctrl-mtk-common-v2.c`.

## Important APIs/data structures

- Direction, enable, and pull constants such as `MTK_INPUT`, `MTK_OUTPUT`, `MTK_DISABLE`, `MTK_ENABLE`, `MTK_PULLDOWN`, and `MTK_PULLUP` normalize common pinconf values.
- Pull-type bit flags classify hardware implementations: `MTK_PULL_PU_PD_TYPE`, `MTK_PULL_PULLSEL_TYPE`, `MTK_PULL_PUPD_R1R0_TYPE`, `MTK_PULL_RSEL_TYPE`, `MTK_PULL_PD_TYPE`, and composite `MTK_PULL_PU_PD_RSEL_TYPE`.
- `PIN_FIELD_CALC()`, `PIN_FIELD()`, and `PINS_FIELD()` construct `struct mtk_pin_field_calc` entries for per-pin or shared-pin register fields.
- `PIN_RSEL()` constructs `struct mtk_pin_rsel` entries mapping encoded RSEL indexes to pull-up and pull-down resistance values.
- The `PINCTRL_PIN_REG_*` enum defines every logical register field the common accessors can address.
- `struct mtk_pin_reg_calc` groups all field ranges for one logical field.
- `struct mtk_pin_desc`, `struct mtk_func_desc`, and `struct mtk_eint_desc` describe pins, mux functions, and EINT mapping.
- `struct mtk_pin_soc` is the SoC contract: register calculations, pins, groups, functions, EINT data, base names, pull types, RSEL table, and callback hooks.
- `struct mtk_pinctrl` is the runtime state shared by common-v2 and Paris code.

## Control flow

The header itself has no runtime control flow, but it defines the flow used by v2 drivers. SoC code fills `struct mtk_pin_soc` with register calculators and callback hooks. Probe code stores that pointer in `struct mtk_pinctrl`. Runtime operations then call the declared helpers, which use the SoC data to resolve fields, update MMIO, configure bias, drive strength, advanced pull/drive, and initialize EINT.

The field macros determine how later calculations work. A `PIN_FIELD()` entry assigns consecutive pins to consecutive bit fields, while `PINS_FIELD()` marks a range where multiple pins share the same field. `PIN_FIELD_CALC()` adds explicit base-index, register-size, and fixed-field controls for complex register layouts.

## Dependencies

This header depends on Linux GPIO driver declarations and on types supplied by the surrounding pinctrl and EINT code included by users. It references `struct mtk_eint_regs`, `struct mtk_eint_hw`, and `struct mtk_eint_pin` through the shared EINT interface. It also assumes generic pinctrl concepts such as `struct group_desc` and `struct pinfunction` are visible to C files that include it through the common Paris include path.

## Integration points

Every newer MediaTek SoC pinctrl file integrates through this header by constructing `mtk_pin_field_calc` arrays, an indexed `mtk_pin_reg_calc` table, pin descriptors, optional pull type arrays, optional RSEL mappings, and a `struct mtk_pin_soc`. The function prototypes are the stable internal API that Paris and SoC files use to select standard bias and drive implementations. `mtk_default_register_base_names[]` supports simple one-base SoCs, while SoCs with split register banks provide their own `base_names`.

## Risks

- The field enum order is an ABI inside the driver family; SoC `reg_cal` tables must index exactly the same values.
- `NO_EINT_SUPPORT` is `U16_MAX` in v2, unlike the legacy header's 8-bit sentinel, so mixing old and new descriptor types would corrupt EINT assumptions.
- `PIN_FIELD()` defaults to base index 0 and 32-bit registers. SoCs with multiple banks or nonstandard register widths must use `PIN_FIELD_CALC()` correctly.
- `struct mtk_pin_soc` has many optional callback pointers. A SoC can compile while omitting a callback needed by a runtime pinconf property, resulting in `-ENOTSUPP` rather than a build error.
- Pull-type arrays are raw `unsigned int *` with no length member, so callers rely on `npins` alignment and disciplined table construction.

## Test/build signals

Build validation comes from compiling SoC files that instantiate every macro and structure field. Good coverage includes one-base and multi-base SoCs, fixed shared fields, RSEL-capable pull types, raw and scaled drive callbacks, and EINT-capable devices. Runtime validation should confirm that the logical enum values in `reg_cal` lead to correct mode, direction, data, pull, drive, IES, SMT, and EINT behavior for representative pins.
