# Research: sources/linux/drivers/pinctrl/sophgo/pinctrl-sg2000.c

## Purpose

This file supplies SG2000-specific pin tables and electrical characteristics for the shared Sophgo CV18xx pinctrl implementation. It is largely generated pinout data plus voltage-aware callbacks for pulls, drive-strength maps, and Schmitt-trigger thresholds.

## Important APIs/Data Structures

`sg2000_pindata` is the file's integration object. It connects `sg2000_pins`, `sg2000_pin_data`, SG2000 power-domain names, `sg2000_vddio_cfg_ops`, and the shared CV18xx operation tables. The power-domain enum names eight domains, including EPHY, MIPI, eMMC, RTC, SD, and VIVO supplies. The VDDIO callbacks return fixed pull values for 1.8 V-only pins and select 1.8 V or 3.3 V maps for dual-voltage pins. Ethernet has a separate output-current map.

## Control Flow

When an OF node matches `"sophgo,sg2000-pinctrl"`, the common Sophgo probe receives `sg2000_pindata`. CV18xx init maps the controller resources. DT parsing validates the per-pin mux encodings against `sg2000_pin_data`, records `power-source` for each domain, and later uses this file's mapping callbacks when generic pinconf requests ask for drive strength, pull resistance, or Schmitt threshold.

## Dependencies

This file depends on `dt-bindings/pinctrl/pinctrl-sg2000.h` for SG2000 pin identifiers and mux constants, and on `pinctrl-cv18xx.h` for table shapes and shared ops. It also uses Linux module, OF, platform driver, pinctrl, and pinmux headers.

## Integration Points

The platform driver is registered with `module_platform_driver`. Its `.probe` is `sophgo_pinctrl_probe`, so this file contributes data only. DTS integration is through `pinmux` values and `power-source` properties interpreted by the shared CV18xx code.

## Risks

The generated `sg2000_pin_data` must stay aligned with `sg2000_pins` and sorted for common bsearch lookup. VDDIO callbacks assume `psmap[pin->power_domain]` has been initialized by DT parsing; missing or conflicting `power-source` entries can cause `-EINVAL` or `-ENOTSUPP`. Shared CV18xx code rejects mixed-domain/mixed-IO groups, so SG2000 pin grouping must respect that constraint.

## Test/Build Signals

Build signals are successful compilation with the SG2000 DT binding and exported CV18xx symbols. Runtime signals include successful probe for `"sophgo,sg2000-pinctrl"`, no invalid mux or power-source errors during DT map creation, and pinconf conversions that round-trip expected drive/schmitt values for both voltage modes.
