# Research: sources/linux/drivers/pinctrl/sophgo/pinctrl-sg2042.c

## Purpose

This file provides SG2042-specific pin descriptors, register offsets, pin flags, and electrical mappings for the shared SG2042-style Sophgo pinctrl operations.

## Important APIs/Data Structures

`sg2042_pindata` is the main data object. It binds `sg2042_pins`, `sg2042_pin_data`, `sg2042_vddio_cfg_ops`, and shared SG2042 operation tables (`sg2042_cfg_ops`, `sg2042_pctrl_ops`, `sg2042_pmx_ops`, `sg2042_pconf_ops`). Pull-up and pull-down callbacks return fixed 35000 and 28000 ohm values. `sg2042_oc_map` maps 16 drive-strength register values to microamp-level output current values. Pin rows use `PINCTRL_PIN` and `SG2042_GENERAL_PIN`; flags identify high-halfword registers, single-pull encoding, no-mux pins, no-output-enable pins, and Ethernet-related pins.

## Control Flow

On OF match `"sophgo,sg2042-pinctrl"`, the common probe uses `sg2042_pindata`. Shared SG2042 ops map the MMIO resource, parse DT groups through Sophgo common code, and later apply mux and pinconf settings using offsets and flags from `sg2042_pin_data`. Electrical conversions call the fixed SG2042 VDDIO callbacks in this file.

## Dependencies

The file depends on `dt-bindings/pinctrl/pinctrl-sg2042.h` for pin IDs, `pinctrl-sg2042.h` for table macros and shared ops, and Linux module/OF/platform/pinctrl headers.

## Integration Points

It integrates with device tree via the compatible string and encoded `pinmux` values. The generated pin tables integrate with the common Sophgo bsearch lookup by `struct sophgo_pin.id`. Generic pinconf clients reach this file indirectly through the shared SG2042 ops and the VDDIO maps here.

## Risks

The SG2042 ops do not validate mux ranges, so bad binding or DTS values can be written. The table's flags are hardware-semantics critical; especially high-halfword and no-output-enable flags. `PIN_FLAG_IS_ETH` is defined and used in data, but the listed shared ops do not branch on it, so its meaning depends on future or unlisted consumers. Table ordering must remain compatible with bsearch lookup.

## Test/Build Signals

Build signals include successful resolution of SG2042 pin binding constants and shared SG2042 exported ops. Runtime evidence includes probe success, valid MMIO resource mapping, DT group creation, correct mux writes for representative pins, and pinconf get/set round-tripping fixed pull values and all 16 drive map entries.
