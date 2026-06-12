# Research: sources/linux/drivers/pinctrl/pinctrl-lantiq.h

## Purpose

This header defines the shared data contract for Lantiq pinctrl drivers. It describes multifunction pins, groups, functions, DT pinconf parameters, controller state, pin numbering, and the registration function implemented by `pinctrl-lantiq.c`.

## Important APIs/Data Structures

- `struct ltq_pinmux_info` is the central SoC-provided descriptor consumed by the shared Lantiq core. It includes MMIO bases, descriptor pointers, pads, MFP entries, groups, functions, config parameters, external interrupt mapping, clocks, and `apply_mux()`.
- `struct ltq_mfp_pin` maps a pin number to up to `LTQ_MAX_MUX` function values.
- `struct ltq_pin_group` names a group, its mux value, and its pin list.
- `struct ltq_pmx_func` maps a function name to supported groups.
- `struct ltq_cfg_param` maps a DT property string to a Lantiq pinconf enum.
- `LTQ_PINCONF_PACK()`, `LTQ_PINCONF_UNPACK_PARAM()`, and `LTQ_PINCONF_UNPACK_ARG()` define the local config encoding used by the shared parser.

## Control Flow

The header itself has no executable flow. SoC drivers populate the declared structures, then pass a `struct ltq_pinmux_info` to `ltq_pinctrl_register()`. The shared core reads the arrays and calls `info->apply_mux()` to perform hardware-specific mux writes.

## Dependencies

The header depends on Linux clock and pinctrl headers, plus local `core.h`. Any source including it must satisfy the pinctrl core types, platform driver type declarations, and clock pointers used in `struct ltq_pinmux_info`.

## Integration Points

The public integration point is `ltq_pinctrl_register(struct platform_device *pdev, struct ltq_pinmux_info *info)`. SoC files integrate by constructing arrays of `ltq_mfp_pin`, `ltq_pin_group`, `ltq_pmx_func`, and `ltq_cfg_param`, wiring an `apply_mux()` callback, and calling that function from their probe path.

## Risks

The structures assume small, fixed mux fanout through `LTQ_MAX_MUX` and a 16-bit argument field in packed pinconf values. SoC code must keep array counts accurate because the shared implementation trusts `num_*` fields. The `enum ltq_pin` numbering exposes GPIO0 through GPIO88 and must stay aligned with SoC pad descriptions.

## Test/Build Signals

Build validation comes from all Lantiq SoC pinctrl users compiling against this header. Useful checks include structure initializer coverage, matching function prototypes, valid pin enum usage, and no drift between `LTQ_MAX_MUX` and SoC multifunction tables.
