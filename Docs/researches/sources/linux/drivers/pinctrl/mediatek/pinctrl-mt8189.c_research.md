# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt8189.c

## Purpose

This file is the MediaTek MT8189 SoC pinctrl driver data source. It does not implement new pinctrl algorithms; instead it provides the SoC-specific register field maps, pull configuration tables, drive-strength tables, external interrupt metadata, and platform-driver binding needed by the shared MediaTek Paris pinctrl core.

The driver covers pins 0 through 182. Generic GPIO mode, direction, input, and output ranges are represented as single contiguous `PIN_FIELD` ranges. Most electrical configuration is described through per-pin `PIN_FIELD_BASE` entries because MT8189 spreads I/O configuration registers across multiple register bases.

## Important APIs and Data Structures

The main public integration object in this file is `mt8189_data`, a `struct mtk_pin_soc`. It wires all local static tables into the common pinctrl code by assigning `reg_cal`, `pins`, `npins`, `ngrps`, `eint_pin`, `eint_hw`, `nfuncs`, `gpio_m`, `base_names`, bias callbacks, pull type metadata, RSEL conversion metadata, and drive callbacks.

Important local tables include:

- `mt8189_pin_mode_range`, `mt8189_pin_dir_range`, `mt8189_pin_di_range`, and `mt8189_pin_do_range`: contiguous GPIO mode, direction, input, and output register mappings for pins 0-182.
- `mt8189_pin_smt_range` and `mt8189_pin_ies_range`: 183-entry Schmitt trigger and input-enable mappings.
- `mt8189_pin_tdsel_range` and `mt8189_pin_rdsel_range`: 183-entry transmit/receive delay-select mappings.
- `mt8189_pin_pu_range` and `mt8189_pin_pd_range`: 155-entry pull-up and pull-down mappings for pins using simple PU/PD controls.
- `mt8189_pin_pupd_range`, `mt8189_pin_r0_range`, and `mt8189_pin_r1_range`: 28-entry mappings for pins using PUPD plus R0/R1 resistor selection.
- `mt8189_pin_drv_range`: 183-entry regular drive-strength mapping.
- `mt8189_pin_drv_adv_range` and `mt8189_pin_rsel_range`: 20-entry advanced drive and resistor-select mappings.
- `mt8189_pin_rsel_val_range`: maps RSEL codes for pins 51-68 and 180-181 to pull-up/pull-down resistor values.
- `mt8189_pull_type`: one pull-type entry per pin, selecting `MTK_PULL_PU_PD_TYPE`, `MTK_PULL_PUPD_R1R0_TYPE`, or `MTK_PULL_PU_PD_RSEL_TYPE`.

The helper macros `PIN_FIELD_BASE` and `PINS_FIELD_BASE` wrap `PIN_FIELD_CALC` with 32-bit register width. `PINS_FIELD_BASE` marks a shared field covering multiple pins; most MT8189 entries are single-pin fields.

## Control Flow

Runtime flow starts when the platform driver is registered from `mt8189_pinctrl_init()` via `arch_initcall`. The registered driver is named `mt8189-pinctrl`, matches the device-tree compatible string `mediatek,mt8189-pinctrl`, and uses `mtk_paris_pinctrl_probe` as its probe function.

The match table stores `&mt8189_data` in `.data`. During probe, the Paris core consumes `mt8189_data`, maps the named register bases, registers the pin controller and GPIO-facing functionality, and uses the `mt8189_reg_cals` lookup table whenever common pin configuration code needs the address and bit position for a pin register operation. Bias and drive operations are delegated to shared callbacks referenced in `mt8189_data`.

## Dependencies

The file includes `pinctrl-mtk-mt8189.h` for SoC pin descriptors, external interrupt pin mappings, register-base names expected by the SoC, and constants referenced by the driver data. It includes `pinctrl-paris.h` for `struct mtk_pin_soc`, register calculation types, Paris probe and PM hooks, shared pinconf callbacks, and macros such as `MTK_RANGE`, `PIN_FIELD`, and `PIN_FIELD_CALC`.

It depends on shared MediaTek helpers such as `mtk_pinconf_bias_set_combo`, `mtk_pinconf_bias_get_combo`, `mtk_pinconf_drive_set_rev1`, `mtk_pinconf_drive_get_rev1`, `mtk_pinconf_adv_drive_set_raw`, `mtk_pinconf_adv_drive_get_raw`, and `debounce_time_mt6765`.

## Integration Points

The device-tree integration point is `mediatek,mt8189-pinctrl`. Register mapping depends on the ten base names listed in `mt8189_pinctrl_register_base_names`: `base`, `bm0`, `bm1`, `bm2`, `lm`, `lt0`, `lt1`, `rb0`, `rb1`, and `rt`. The `i_base` values in every `PIN_FIELD_BASE` entry index this name array, so the order is part of the ABI between the source table and the device-tree resource layout.

External interrupt integration uses `mt8189_eint_hw` with a 3-port EINT block, `ap_num` 210, debounce count 32, and the MT6765 debounce timing table. Unlike MT8192 and MT8195 in this subset, `mt8189_data` also supplies `eint_pin = eint_pins_mt8189`, so the EINT pin mapping is explicitly attached from the SoC header.

## Risks

The major risk is table accuracy. A wrong base index, offset, bit, or field width silently redirects pin configuration to the wrong register bit. This is especially sensitive for MT8189 because the file has complete per-pin SMT, IES, TDSEL, RDSEL, and drive mappings plus mixed pull models.

Pull configuration is another risk area. `mt8189_pull_type` must stay aligned with the corresponding PU/PD, PUPD/R0/R1, and RSEL range tables. Pins 51-68 and 180-181 use RSEL values; pins 44-47 and 156-179 use PUPD/R0/R1; most other pins use simple PU/PD. A mismatch can produce invalid bias behavior even if the raw register mappings compile.

Advanced drive and RSEL are sparse. The common code must only request those controls for pins covered by the sparse tables, or return an unsupported result cleanly.

## Test and Build Signals

A build signal is that this file compiles as part of the Linux MediaTek pinctrl driver set with the MT8189 header and Paris pinctrl core available. The file has no local unit tests and no executable self-test path; validation is primarily compile coverage plus boot/probe testing on an MT8189 device tree using `mediatek,mt8189-pinctrl`.

Useful runtime signals are successful platform probe, correct mapping of all ten register bases, visible pinctrl groups for `mtk_pins_mt8189`, working GPIO direction/value operations, valid bias and drive-strength changes through pinconf, and EINT debounce/interrupt behavior across the 210 AP interrupt lines.
