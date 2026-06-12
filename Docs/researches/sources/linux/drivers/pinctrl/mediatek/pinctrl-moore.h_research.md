# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-moore.h

## Purpose
This header defines the public macros and probe declaration for MediaTek Moore-style pinctrl drivers. It packages common pin, group, function, and range initializers around the shared v2 MediaTek pinctrl structures.

## Important APIs/Data Structures
- `MTK_RANGE(_a)`: initializes range metadata from an array.
- `MTK_PIN(...)`: creates an `mtk_pin_desc` initializer with pin number, name, EINT mux/number, drive group index, and no per-pin function table.
- `PINCTRL_PIN_GROUP(_name_, id)`: creates a generic group descriptor from `id##_pins` and attaches `id##_funcs` as group data.
- `PINCTRL_PIN_FUNCTION(_name_, id)`: creates a generic pin function from `id##_groups`.
- `mtk_moore_pinctrl_probe()`: probe helper implemented by `pinctrl-moore.c`.

## Control Flow
The header has no executable runtime flow. Its macros are expanded by SoC-specific Moore drivers to build static descriptors, and those descriptors are consumed when the SoC driver calls `mtk_moore_pinctrl_probe()`.

## Dependencies
It includes Linux platform, OF, pinctrl, pinmux, pinconf, generic pinconf, internal pinctrl core headers, EINT definitions, and `pinctrl-mtk-common-v2.h`.

## Integration Points
Moore SoC files include this header to avoid duplicating descriptor boilerplate. The generated descriptors feed the shared Moore core, generic pinctrl group/function registration, and EINT/GPIO integration.

## Risks
The macros rely on naming conventions such as `id##_pins`, `id##_funcs`, and `id##_groups`; a mismatch fails compilation or attaches wrong data. `MTK_PIN` sets `.funcs = NULL`, so Moore group data must supply mux modes separately. Incorrect EINT mux/number values in macro invocations propagate to GPIO IRQ mapping.

## Test/Build Signals
Build signals come from compiling at least one Moore SoC descriptor that uses each macro. Runtime validation should focus on whether the generated groups/functions expose expected names and pin lists through the generic pinctrl core.
