# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mtk-common-v2.c

## Purpose

`pinctrl-mtk-common-v2.c` is the reusable register and pin-configuration library for newer MediaTek pinctrl drivers. It translates logical pin fields into MMIO writes, provides EINT bridge callbacks, and implements several generations of MediaTek bias, pull-resistor, drive-strength, advanced-pull, and advanced-drive helpers exported to SoC-specific drivers and the Paris pinctrl layer.

## Important APIs/data structures

- `struct mtk_drive_desc` and `mtk_drive[]` encode drive-strength groups used by rev0 and rev1 drive helpers.
- `mtk_rmw()` is the exported locked read/modify/write primitive over `struct mtk_pinctrl` base arrays.
- `mtk_hw_pin_field_lookup()` performs binary-search lookup in `hw->soc->reg_cal[field]` and calculates base index, register offset, mask, bit position, and cross-register continuation.
- `mtk_hw_set_value()` and `mtk_hw_get_value()` are the core field accessors used by nearly all higher-level helpers.
- `mtk_build_eint()` allocates and initializes `struct mtk_eint` for v2/Paris users with extra EINT register resources following the normal pinctrl base resources.
- Bias helpers include simple PU/PD, rev1 pullen/pullsel, combo pull-type selection, PUPD/R0/R1, RSEL, and PU/PD-plus-RSEL paths.
- Drive helpers include E4/E8 rev0, `DRV` rev1, raw `DRV`, advanced drive split over `DRV_EN`/`DRV_E0`/`DRV_E1`, and raw `DRV_ADV`.
- `EXPORT_SYMBOL_GPL()` exposes these helpers to the SoC pinctrl modules.

## Control flow

Field operations start with `mtk_hw_set_value()` or `mtk_hw_get_value()`. They validate the field enum, locate the pin's range in the SoC `reg_cal` table, calculate the target field, then access one register or split the access across two registers if the bit field crosses a register boundary. Writes use `mtk_rmw()` under `hw->lock`; reads use relaxed MMIO loads.

EINT setup starts in `mtk_build_eint()`. It verifies that EINT support is enabled and the DT node has `interrupt-controller`, allocates `struct mtk_eint`, maps EINT register resources after the normal pinctrl base resources, parses the IRQ, fills the shared EINT callbacks, and calls `mtk_eint_do_init()`. The EINT callbacks translate EINT numbers to GPIO pins, read GPIO state, and set the pin mux/direction/input-enable required for interrupt use.

Pinconf helpers are layered. Basic bias helpers write PU/PD or PULLEN/PULLSEL fields directly. Combo helpers inspect `hw->soc->pull_type[desc->number]` when present and try the supported pull implementation in priority order: RSEL, pull-down-only, PU/PD, PULLSEL/PULLEN, and PUPD/R1/R0. Drive helpers convert requested milliamps through `mtk_drive[]` for normalized APIs or write raw hardware values for advanced paths.

## Dependencies

This file depends on `pinctrl-mtk-common-v2.h` for `struct mtk_pinctrl`, `struct mtk_pin_soc`, field enums, pull-type constants, and function prototypes. It depends on `mtk-eint.h` and the shared EINT implementation for interrupt setup. It uses Linux MMIO, OF, IRQ, module, platform device, GPIO driver, and generic MTK pinctrl binding constants for pull encodings.

## Integration points

SoC files integrate by providing `struct mtk_pin_soc.reg_cal`, optional `pull_type`, optional RSEL mappings, EINT hardware data, and function pointers that select these helpers. Paris pinctrl code uses `mtk_hw_set_value()` and `mtk_hw_get_value()` for mode, direction, data, bias, drive, and input-enable/Schmitt operations. EINT integration uses `mtk_eint_xt` to map EINT lines back to GPIO numbers and configure pads for interrupt mode.

## Risks

- `mtk_hw_pin_field_lookup()` assumes each field range table is sorted by ascending pin range. Unsorted SoC data breaks lookups without a compile-time failure.
- Field masks use `1 << c->x_bits`, so invalid widths at or above the native int width would overflow; SoC tables must keep widths sane.
- Cross-register writes are split into two read/modify/write operations, so they are protected by per-register locks but not committed atomically as a combined logical field.
- Some advanced-pull error paths return `0` after failed R0/R1 writes, which can mask unsupported or failed partial configuration.
- Combo pull selection silently depends on `pull_type` length matching the SoC pin count.
- `mtk_build_eint()` treats `of_iomap()` failures with `IS_ERR()`, while NULL mapping failure is the more common OF mapping signal; callers should test EINT probe paths on real DT resources.

## Test/build signals

Build signals include successful compilation of exported helpers against all v2/Paris SoC users and modpost resolution of `EXPORT_SYMBOL_GPL()` references. Runtime tests should exercise normal and cross-register field access, invalid field and unsupported pin paths, each bias helper family, RSEL SI-unit readback, rev0/rev1/raw/advanced drive helpers, EINT setup with multiple EINT base resources, GPIO-to-EINT translation, and concurrent pinconf writes that rely on `hw->lock`.
