# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-common.h

## Purpose

`pinctrl-mtk-common.h` defines the legacy MediaTek pinctrl data contract shared by older SoC data files and `pinctrl-mtk-common.c`. It provides macros for describing pins, functions, EINT mappings, drive groups, special pull registers, and irregular input-enable/Schmitt ranges, plus the common initializer and helper prototypes.

## Important APIs/data structures

- `NO_EINT_SUPPORT`, `MT_EDGE_SENSITIVE`, `MT_LEVEL_SENSITIVE`, and debounce bit constants support EINT metadata and register programming conventions.
- `struct mtk_desc_function`, `struct mtk_desc_eint`, and `struct mtk_desc_pin` describe a pin's pinctrl descriptor, EINT mux/number, and supported alternate functions.
- `MTK_PIN()`, `MTK_EINT_FUNCTION()`, and `MTK_FUNCTION()` build pin descriptor arrays with sentinel-terminated function lists.
- `SET_ADDR()` and `CLR_ADDR()` compute set/clear register aliases from a base register and the SoC `port_align`.
- `struct mtk_pinctrl_group` represents the common core's one-pin group model.
- `struct mtk_drv_group_desc`, `struct mtk_pin_drv_grp`, and their macros describe drive-current scaling and per-pin drive register placement.
- `struct mtk_pin_spec_pupd_set_samereg` describes pins with same-register PUPD/R1/R0 pull control.
- `struct mtk_pin_ies_smt_set` describes pin ranges sharing input-enable or Schmitt-trigger bits.
- `struct mtk_pinctrl_devdata` is the SoC-specific hardware description consumed by the common probe.
- `struct mtk_pinctrl` is the legacy runtime state holding regmaps, pinctrl descriptor, GPIO chip, groups, devdata, and EINT state.

## Control flow

The header's macros are used by SoC headers and C files to build static data. At probe time, `mtk_pctrl_common_probe()` retrieves a `struct mtk_pinctrl_devdata` from device match data and passes it to `mtk_pctrl_init()`. The common implementation then uses the offsets, masks, mode layout, callback pointers, and arrays declared through this header to service runtime pinctrl, pinmux, pinconf, GPIO, and EINT operations.

Special helper prototypes expose common behavior to SoC data. `mtk_pctrl_spec_pull_set_samereg()` handles entries built with `MTK_PIN_PUPD_SPEC_SR()`, while `mtk_pconf_spec_set_ies_smt_range()` handles entries built with `MTK_PIN_IES_SMT_SPEC()`.

## Dependencies

This header depends on Linux pinctrl descriptors, regmap, generic pinconf parameters, and `mtk-eint.h`. Users must include appropriate Linux module/platform/OF support in their C files. The structures in this header are paired specifically with `pinctrl-mtk-common.c`; they are not interchangeable with the newer common-v2 structures.

## Integration points

Legacy SoC pin tables integrate through `MTK_PIN()` arrays. Legacy SoC driver files integrate by filling `struct mtk_pinctrl_devdata` with those pins, register offsets, drive tables, special tables, optional callback hooks, EINT data, and mode field geometry. Platform drivers usually expose `.probe = mtk_pctrl_common_probe` and provide the devdata through the OF match table. Suspend and resume users integrate through `mtk_eint_pm_ops`.

## Risks

- The legacy EINT sentinel is `255`, stored in `unsigned char` fields; SoCs with EINT numbers that need wider sentinels must not use this descriptor format.
- `MTK_PIN()` ignores its `_pad` and `_chip` macro arguments in the initializer, so those arguments are documentary compatibility rather than active data.
- Function arrays are compound literals with a zero sentinel; missing or malformed sentinels would break validation loops.
- `struct mtk_pinctrl_devdata` mixes offsets, mode geometry, callbacks, and EINT data. A driver can compile with internally inconsistent values that only fail at runtime.
- `mt8365_set_clr_mode` is embedded as a named special-case callback in the generic devdata, which couples the common header to one SoC quirk.

## Test/build signals

Build validation comes from compiling legacy SoC pin headers and C files that instantiate each macro and initializer field. Runtime validation should include a SoC using normal pull registers, one using same-register PUPD/R1/R0, one using irregular IES/SMT ranges, one with GPIO/EINT enabled, and one with no second regmap to confirm `type1_start`/`type1_end` behavior remains correct.
