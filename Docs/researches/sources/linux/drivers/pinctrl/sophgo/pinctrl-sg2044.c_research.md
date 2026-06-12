# Research: sources/linux/drivers/pinctrl/sophgo/pinctrl-sg2044.c

## Purpose

This file supplies SG2044-specific pin descriptors, register offsets, flags, and electrical maps for the shared SG2042-style Sophgo pinctrl implementation.

## Important APIs/Data Structures

`sg2044_pindata` connects the SG2044 tables and callbacks to the common probe. It references `sg2044_pins`, `sg2044_pin_data`, `sg2044_vddio_cfg_ops`, and the shared `sg2042_*` operation tables. Pull callbacks return fixed 19500 ohm pull-up and 23200 ohm pull-down values. `sg2044_oc_map` provides a 16-entry drive-strength mapping from register values to output current. Pin rows use `SG2042_GENERAL_PIN` with SG2042-style flags.

## Control Flow

The OF compatible `"sophgo,sg2044-pinctrl"` supplies `sg2044_pindata` to `sophgo_pinctrl_probe`. The shared SG2042 ops map the MMIO window, create groups from DT, write mux values into per-pin 16-bit fields, and compute pinconf value/mask updates. Electrical conversions call the fixed SG2044 VDDIO callbacks.

## Dependencies

This file depends on `dt-bindings/pinctrl/pinctrl-sg2044.h`, `pinctrl-sg2042.h`, and Linux module/platform/OF/pinctrl headers. It shares implementation with SG2042 through exported ops in `pinctrl-sg2042-ops.c`.

## Integration Points

The integration path is data-driven: platform driver match data feeds the common Sophgo probe, and DT pin groups feed the common mapper. Generic pinconf properties for bias, drive strength, and Schmitt enable are interpreted by SG2042 shared ops with SG2044 electrical values.

## Risks

The file's comment still names SG2042, which is cosmetic but can confuse maintenance. As with SG2042, mux range validation is not implemented in the shared SG2042 ops. Generated table correctness is essential for offsets and flags; no-output-enable and no-pinmux flags alter behavior. Table ordering must support bsearch lookup.

## Test/Build Signals

Build should verify SG2044 binding constants and shared SG2042 ops link correctly. Runtime tests should probe `"sophgo,sg2044-pinctrl"`, apply representative groups, exercise fixed pull values, drive-strength map boundaries, and no-mux/no-output-enable pin behavior.
