# Research: sources/linux/include/dt-bindings/reset/econet,en751221-scu.h

## Purpose
This header defines reset-controller binding constants: reset-line IDs, register-bit selectors, or subsystem-local reset indexes for `econet,en751221-scu`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `__DT_BINDINGS_RESET_CONTROLLER_ECONET_EN751221_H_`.
- Includes: none.
- Public macro surface: 42 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `EN751221` (42).
- Value shape: direct numeric assignments span `0` through `41`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `EN751221_XPON_PHY_RST`, `EN751221_PCM1_ZSI_ISI_RST`, `EN751221_FE_QDMA1_RST`, `EN751221_FE_QDMA2_RST`, `EN751221_FE_UNZIP_RST`, `EN751221_PCM2_RST`, `EN751221_PTM_MAC_RST`, `EN751221_CRYPTO_RST`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 42 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS consumers use these macros in `resets` properties with a reset-controller phandle. The controller driver maps each ID to a reset line, register bit, bank-local offset, or firmware reset command.

## Risks
Reset IDs often map directly to hardware bits. A wrong value can assert the wrong reset or leave a block held in reset, and compilation will not catch the semantic error. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `EN751221_XPON_PHY_RST`, `EN751221_PCM1_ZSI_ISI_RST`, `EN751221_FE_QDMA1_RST`. Run `dtbs_check` for `resets` users and, where practical, assert/deassert representative lines through provider debug or probe paths. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
