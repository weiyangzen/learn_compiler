# Research: sources/linux/include/dt-bindings/reset/altr,rst-mgr-a10.h

## Purpose
This header defines reset-controller binding constants: reset-line IDs, register-bit selectors, or subsystem-local reset indexes for `altr,rst-mgr-a10`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_RESET_ALTR_RST_MGR_A10_H`.
- Includes: none.
- Public macro surface: 72 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `EMAC0` (2), `EMAC1` (2), `EMAC2` (2), `USB0` (2), `USB1` (2), `NAND` (2).
- Value shape: direct numeric assignments span `0` through `224`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `CPU0_RESET`, `CPU1_RESET`, `WDS_RESET`, `SCUPER_RESET`, `EMAC0_RESET`, `EMAC1_RESET`, `EMAC2_RESET`, `USB0_RESET`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 72 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS consumers use these macros in `resets` properties with a reset-controller phandle. The controller driver maps each ID to a reset line, register bit, bank-local offset, or firmware reset command.

## Risks
Reset IDs often map directly to hardware bits. A wrong value can assert the wrong reset or leave a block held in reset, and compilation will not catch the semantic error. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `CPU0_RESET`, `CPU1_RESET`, `WDS_RESET`. Run `dtbs_check` for `resets` users and, where practical, assert/deassert representative lines through provider debug or probe paths. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
