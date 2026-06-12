# Research: sources/linux/include/dt-bindings/i3c/i3c.h

## Purpose
This header defines device-tree constants for I3C descriptors, including maximum read/write length sentinels, HDR capability masks, and master handoff mode values.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_I3C_I3C_H`.
- Includes: none; the header is self-contained.
- Public macro surface: 5 object-like constants and 0 function-like helper macros.
- Dominant macro families: `I2C` (5).
- Representative macros: `I2C_FM = (1 << 4)`, `I2C_FM_PLUS = (0 << 4)`, `I2C_FILTER = (0 << 5)`, `I2C_NO_FILTER_HIGH_FREQUENCY = (1 << 5)`, `I2C_NO_FILTER_LOW_FREQUENCY = (2 << 5)`.

## Control flow
There is no runtime control flow. The header is a flat table of symbolic constants; consumers select a macro in DTS/C source, the preprocessor substitutes the numeric value, and the kernel binding parser or driver later interprets that value.

## Dependencies
The file has no direct includes, so its only dependency is the C preprocessor/device-tree preprocessing environment that expands macros before dtc or C compilation.

## Integration points
I3C controller/device bindings use these constants in capability and mode properties. They bridge DTS property values to I3C core logic that negotiates HDR modes, length limits, and master handoff behavior.

## Risks
Because this is binding ABI, renumbering or reusing existing macro values can silently break existing device trees even when compilation still succeeds. Capability masks must stay aligned with the I3C core interpretation of HDR modes and transfer limits, or a device can advertise unsupported bus behavior.

## Test/build signals
A preprocessing smoke test should include this header from a minimal DTS or C snippet and reference several representative macros. For I3C constants, dt-binding schema examples should cover HDR capability masks and transfer limit sentinels. No runtime unit test is implied by this file alone because it contains declarations, not executable code.
