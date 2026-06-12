# Research: sources/linux/drivers/pinctrl/sophgo/pinctrl-cv1812h.c

## Purpose

This file is the CV1812H-specific data provider for the Sophgo CV18xx pinctrl implementation. It does not implement the generic pinctrl state machine itself; instead it supplies the CV1812H pin list, per-pin mux/config register metadata, power-domain names, voltage-dependent electrical mappings, OF match table, and platform driver registration.

## Important APIs/Data Structures

The central exported-to-core object is `cv1812h_pindata`, a `struct sophgo_pinctrl_data` consumed by `sophgo_pinctrl_probe`. It binds `cv1812h_pins`, `cv1812h_pin_data`, `cv1812h_power_domain_desc`, `cv1812h_vddio_cfg_ops`, and the shared CV18xx ops (`cv1800_cfg_ops`, `cv1800_pctrl_ops`, `cv1800_pmx_ops`, `cv1800_pconf_ops`). The `cv1812h_get_pull_up`, `cv1812h_get_pull_down`, `cv1812h_get_oc_map`, and `cv1812h_get_schmitt_map` callbacks translate generic pinconf requests into board-voltage-sensitive resistor, drive-strength, and Schmitt-threshold values. Pin rows are described with `PINCTRL_PIN`, `CV1800_GENERAL_PIN`, `CV1800_FUNC_PIN`, and `CV1800_GENERATE_PIN_MUX2`.

## Control Flow

Device matching on `"sophgo,cv1812h-pinctrl"` returns `cv1812h_pindata` to the common probe. The shared CV18xx init maps `"sys"` and `"rtc"` resources, while DT parsing later verifies each `pinmux` value against the per-pin mux limits in this file. During pinconf conversion, the shared CV18xx code calls this file's VDDIO callbacks with the per-domain `power_cfg` selected from DT `power-source`.

## Dependencies

This file depends on `dt-bindings/pinctrl/pinctrl-cv1812h.h` for pin IDs and mux constants, `pinctrl-cv18xx.h` for data layout/macros, and the common Sophgo helpers through that header. It also depends on Linux module, platform device, OF, pinctrl, and pinmux APIs.

## Integration Points

The file integrates with the common Sophgo driver through `sophgo_pinctrl_probe` and with the CV18xx implementation through the shared ops. Device tree consumers provide pin groups with encoded `pinmux` values and `power-source`; these are validated against `cv1812h_pin_data` and converted with the electrical maps here.

## Risks

The file is generated from vendor pinout definitions, so table ordering and ID correctness are critical because `sophgo_get_pin` bsearches `pindata`. Invalid or missing `power-source` values can make pull/drive/schmitt conversion fail. Audio and Ethernet pin types are intentionally unsupported for some generic pinconf paths in the shared CV18xx code. Any mismatch between `cv1812h_pins` and `cv1812h_pin_data` sizes or order would affect registration and lookup.

## Test/Build Signals

Build coverage comes from compiling the CV1812H platform driver and resolving the referenced DT binding constants. Runtime signals include successful probe, successful mapping of `"sys"` and `"rtc"` resources by shared CV18xx init, no DT validation errors for `pinmux`/`power-source`, and readable debugfs pin output showing mux/conf state.
