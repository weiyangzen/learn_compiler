# Research: sources/linux/include/dt-bindings/reset/canaan,k230-rst.h

## Purpose
This header defines reset-controller binding constants: reset-line IDs, register-bit selectors, or subsystem-local reset indexes for `canaan,k230-rst`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_CANAAN_K230_RST_H_`.
- Includes: none.
- Public macro surface: 80 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `RST` (80).
- Value shape: direct numeric assignments span `0` through `79`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `RST_CPU0`, `RST_CPU1`, `RST_CPU0_FLUSH`, `RST_CPU1_FLUSH`, `RST_AI`, `RST_VPU`, `RST_HISYS`, `RST_HISYS_AHB`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 80 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS consumers use these macros in `resets` properties with a reset-controller phandle. The controller driver maps each ID to a reset line, register bit, bank-local offset, or firmware reset command.

## Risks
Reset IDs often map directly to hardware bits. A wrong value can assert the wrong reset or leave a block held in reset, and compilation will not catch the semantic error. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `RST_CPU0`, `RST_CPU1`, `RST_CPU0_FLUSH`. Run `dtbs_check` for `resets` users and, where practical, assert/deassert representative lines through provider debug or probe paths. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
