# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt2712.c

## Purpose
This file supplies the legacy MediaTek common pinctrl descriptor for the MT2712 ARM64 SoC. It describes pin-specific pull, input-enable, Schmitt trigger, and drive-strength register layouts and registers the platform driver that hands this data to the common MediaTek pinctrl core.

## Important APIs/Data Structures
- `mt2712_spec_pupd`: special same-register pull-up/down definitions for selected pins.
- `mt2712_smt_set` and `mt2712_ies_set`: Schmitt trigger and input-enable register range tables.
- `mt2712_drv_grp` and `mt2712_pin_drv`: drive-strength classes and per-pin drive register mappings.
- `mt2712_pinctrl_data`: `struct mtk_pinctrl_devdata` containing pin table pointers, register offsets, mux format fields, and EINT hardware capabilities.
- `mt2712_pctrl_match`: OF match table for `mediatek,mt2712-pinctrl`.

## Control Flow
OF matching selects `mt2712_pinctrl_data`, and the platform driver's probe is the shared `mtk_pctrl_common_probe`. The common core uses this descriptor to register pins, configure mux/direction/data registers, apply special pull handling through `mtk_pctrl_spec_pull_set_samereg`, apply IES/SMT ranges through `mtk_pconf_spec_set_ies_smt_range`, and initialize EINT support. Registration occurs from an `arch_initcall`.

## Dependencies
The file depends on the legacy MediaTek pinctrl common core, MT2712 pin definitions from `pinctrl-mtk-mt2712.h`, generic pinconf bindings, OF platform support, regmap, and EINT PM/debounce support from the MediaTek EINT implementation.

## Integration Points
The descriptor integrates MT2712 firmware pinctrl nodes with the shared MediaTek pinctrl/GPIO/EINT path. Its EINT metadata advertises 229 AP EINT lines, 40 debounce-capable lines, and the MT2701 debounce timing table.

## Risks
The main risks are descriptor drift and table mistakes: off-by-one pin ranges, wrong bit positions, or mismatched drive group classes affect only the related pins and may not be caught by generic tests. Reusing the MT2701 debounce table must match MT2712 hardware. Since probe is delegated, failures often surface in the common core rather than this file.

## Test/Build Signals
Build with `CONFIG_PINCTRL_MT2712` should compile the descriptor with the legacy common core. Runtime validation should cover OF match/probe, mux and GPIO direction/data operations, pull-up/down on special pins, IES/SMT range programming, drive-strength values, EINT mapping/debounce, and PM wake behavior through `mtk_eint_pm_ops`.
