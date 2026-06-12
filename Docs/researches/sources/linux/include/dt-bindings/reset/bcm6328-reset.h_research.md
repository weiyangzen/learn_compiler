# Research: sources/linux/include/dt-bindings/reset/bcm6328-reset.h

## Purpose
This header defines reset-controller binding constants: reset-line IDs, register-bit selectors, or subsystem-local reset indexes for `bcm6328-reset`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `__DT_BINDINGS_RESET_BCM6328_H`.
- Includes: none.
- Public macro surface: 11 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `BCM6328` (11).
- Value shape: direct numeric assignments span `0` through `10`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `BCM6328_RST_SPI`, `BCM6328_RST_EPHY`, `BCM6328_RST_SAR`, `BCM6328_RST_ENETSW`, `BCM6328_RST_USBS`, `BCM6328_RST_USBH`, `BCM6328_RST_PCM`, `BCM6328_RST_PCIE_CORE`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 11 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS consumers use these macros in `resets` properties with a reset-controller phandle. The controller driver maps each ID to a reset line, register bit, bank-local offset, or firmware reset command.

## Risks
Reset IDs often map directly to hardware bits. A wrong value can assert the wrong reset or leave a block held in reset, and compilation will not catch the semantic error. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `BCM6328_RST_SPI`, `BCM6328_RST_EPHY`, `BCM6328_RST_SAR`. Run `dtbs_check` for `resets` users and, where practical, assert/deassert representative lines through provider debug or probe paths. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
