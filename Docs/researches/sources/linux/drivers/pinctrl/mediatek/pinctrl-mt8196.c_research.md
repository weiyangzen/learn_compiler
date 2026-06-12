# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt8196.c

## Purpose

`pinctrl-mt8196.c` is the MT8196 SoC description for the newer MediaTek "Paris" pinctrl stack. It does not implement generic pinctrl algorithms itself; instead, it provides the register field maps, pull-type policy, resistance-selection table, EINT hardware limits, register-bank names, and platform-driver binding needed by the shared Paris/common-v2 code to expose MT8196 pins to Linux pinctrl, pinmux, pinconf, GPIO, and EINT users.

## Important APIs/data structures

- `PIN_FIELD_BASE()` and `PINS_FIELD_BASE()` wrap `PIN_FIELD_CALC()` so per-pin register fields can point at one of MT8196's named register bases instead of assuming only base index 0.
- `mt8196_pin_*_range[]` arrays describe the register layout for mode, direction, input data, output data, Schmitt trigger, input enable, pull direction, R0/R1 pull resistors, pull-up, pull-down, drive strength, advanced drive, and resistance select.
- `mt8196_pin_rsel_val_range[]` maps selected pin ranges and RSEL indexes to pull-up and pull-down resistance values in SI units.
- `mt8196_pull_type[]` gives a per-pin pull implementation type, choosing among `MTK_PULL_PU_PD_TYPE`, `MTK_PULL_PU_PD_RSEL_TYPE`, and `MTK_PULL_PUPD_R1R0_TYPE`.
- `mt8196_reg_cals[PINCTRL_PIN_REG_MAX]` is the dispatch table consumed by `mtk_hw_set_value()` and `mtk_hw_get_value()` in the common-v2 layer.
- `mt8196_pinctrl_register_base_names[]` defines 16 register resources: `"base"`, `"rt"`, `"rm1"`, `"rm2"`, `"rb"`, `"bm1"`, `"bm2"`, `"bm3"`, `"lt"`, `"lm1"`, `"lm2"`, `"lb1"`, `"lb2"`, `"tm1"`, `"tm2"`, and `"tm3"`.
- `mt8196_eint_hw` declares EINT geometry with `port_mask = 0xf`, three ports, 293 AP EINTs, 32 debounce counters, and the MT6765 debounce-time table.
- `mt8196_data` is the central `struct mtk_pin_soc` passed to the Paris probe path.
- `mt8196_pinctrl_of_match` and `mt8196_pinctrl_driver` bind compatible `"mediatek,mt8196-pinctrl"` to `mtk_paris_pinctrl_probe`.

## Control flow

At `arch_initcall`, `mt8196_pinctrl_init()` registers `mt8196_pinctrl_driver`. Device-tree matching supplies `mt8196_data` to the shared Paris probe function. The shared probe uses `base_names` to map the MMIO resources, `mtk_pins_mt8196` and `eint_pins_mt8196` from the included MT8196 header to enumerate pins and EINT mappings, and `mt8196_reg_cals` to translate logical pinconf operations into concrete register offsets and bit fields.

Runtime pinmux and pinconf requests are driven by the common-v2/Paris callbacks. A request such as changing direction, reading input, setting output, enabling Schmitt trigger, configuring pull bias, setting drive strength, or programming advanced drive indexes into `mt8196_reg_cals`; the matching range entry calculates the bank, register offset, bit position, and width. Pull configuration first consults `mt8196_pull_type[]` so the shared combo helper chooses the correct PU/PD, PU/PD plus RSEL, or PUPD/R0/R1 programming sequence. RSEL-capable pins can use `mt8196_pin_rsel_val_range[]` to translate between encoded indexes and resistance values.

## Dependencies

This file depends on `pinctrl-mtk-mt8196.h` for the pin descriptor and EINT-pin arrays, and on `pinctrl-paris.h` for the shared Paris probe, PM operations, and helper macros that connect `struct mtk_pin_soc` to Linux pinctrl. Its register-field and pull-type constants come from the common-v2 header included through the Paris stack. It also depends on the shared MediaTek EINT code through the `mtk_eint_hw` contract and the debounce-time table named in `mt8196_eint_hw`.

## Integration points

The exported integration boundary is the platform driver compatible string `"mediatek,mt8196-pinctrl"`. Board device trees must provide the register resources in the same order as `mt8196_pinctrl_register_base_names[]`; otherwise field entries that reference base indexes 1 through 15 will access the wrong region or fail during shared probing. Pin consumers integrate through standard pinctrl states, GPIO requests, generic pinconf properties, and interrupt-controller/EINT mappings. The drive hooks in `mt8196_data` select rev1 drive-strength encoding plus raw advanced-drive support, while bias hooks select the combo pull handler.

## Risks

- The file is almost entirely register data; off-by-one pin ranges, wrong base indexes, or wrong bit positions can silently configure unrelated pads.
- The shared field lookup assumes ranges are sorted by pin number for binary search. Any future insertion that breaks ordering can make supported fields look unsupported.
- `mt8196_pull_type[]` must stay aligned with `mtk_pins_mt8196`; a missing or shifted entry changes how every following pin's pull bias is programmed.
- RSEL data is duplicated across many pin ranges with encoded indexes 0 through 7. Incorrect SI-unit mapping can make generic pull-resistance requests report or select the wrong resistance.
- Multi-bank register naming is a hard DT ABI dependency because the source uses explicit base indexes throughout the field arrays.
- EINT declares more AP lines than debounce counters, so debounce tests need to cover both debounced and non-debounced interrupt lines.

## Test/build signals

Compile coverage should include this driver with the shared Paris/common-v2 MediaTek pinctrl code and the MT8196 pin descriptor header. Probe success is visible when a `"mediatek,mt8196-pinctrl"` node registers a pinctrl device and, if marked as an interrupt controller, initializes EINT with the declared hardware limits. Runtime validation should exercise representative pins from each register base and pull type: GPIO direction/data, mux mode, input-enable/Schmitt, PU/PD-only bias, PUPD/R0/R1 bias, RSEL-backed bias, rev1 drive strength, raw advanced drive, and EINT translation/debounce behavior.
