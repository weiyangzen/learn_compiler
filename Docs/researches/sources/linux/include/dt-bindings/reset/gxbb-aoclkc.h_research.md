# Research: sources/linux/include/dt-bindings/reset/gxbb-aoclkc.h

## Purpose
This header defines reset-controller binding constants: reset-line IDs, register-bit selectors, or subsystem-local reset indexes for `gxbb-aoclkc`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `DT_BINDINGS_RESET_AMLOGIC_MESON_GXBB_AOCLK`.
- Includes: none.
- Public macro surface: 6 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `RESET` (6).
- Value shape: direct numeric assignments span `0` through `5`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `RESET_AO_REMOTE`, `RESET_AO_I2C_MASTER`, `RESET_AO_I2C_SLAVE`, `RESET_AO_UART1`, `RESET_AO_UART2`, `RESET_AO_IR_BLASTER`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 6 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS consumers use these macros in `resets` properties with a reset-controller phandle. The controller driver maps each ID to a reset line, register bit, bank-local offset, or firmware reset command.

## Risks
Reset IDs often map directly to hardware bits. A wrong value can assert the wrong reset or leave a block held in reset, and compilation will not catch the semantic error. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `RESET_AO_REMOTE`, `RESET_AO_I2C_MASTER`, `RESET_AO_I2C_SLAVE`. Run `dtbs_check` for `resets` users and, where practical, assert/deassert representative lines through provider debug or probe paths. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
