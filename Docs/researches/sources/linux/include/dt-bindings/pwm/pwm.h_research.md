# Research: sources/linux/include/dt-bindings/pwm/pwm.h

## Purpose
This header defines PWM binding constants: flags, firmware channel IDs, or specifier values for `pwm`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_PWM_PWM_H`.
- Includes: none.
- Public macro surface: 1 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `PWM` (1).
- Value shape: no direct numeric-only assignments were parsed; string constants: 0; alias constants: 0; expression constants: 1.
- Representative macros: `PWM_POLARITY_INVERTED`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 1 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
PWM consumers and providers use these constants in PWM specifier cells or firmware-specific properties. The provider decodes the values as flags, channel selectors, or capability IDs.

## Risks
PWM flags and IDs are compact ABI values. Changing them can invert polarity, select the wrong channel, or break existing DTS files. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `PWM_POLARITY_INVERTED`. Run `dtbs_check` for PWM specifiers and confirm the provider decodes flags or firmware IDs as expected. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
