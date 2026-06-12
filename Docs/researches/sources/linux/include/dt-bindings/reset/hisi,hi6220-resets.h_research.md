# Research: sources/linux/include/dt-bindings/reset/hisi,hi6220-resets.h

## Purpose
This header defines reset-controller binding constants: reset-line IDs, register-bit selectors, or subsystem-local reset indexes for `hisi,hi6220-resets`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_RESET_CONTROLLER_HI6220`.
- Includes: none.
- Public macro surface: 71 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `PERIPH` (58), `MEDIA` (7), `AO` (6).
- Value shape: direct numeric assignments span `0` through `1288`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `PERIPH_RSTDIS0_MMC0`, `PERIPH_RSTDIS0_MMC1`, `PERIPH_RSTDIS0_MMC2`, `PERIPH_RSTDIS0_NANDC`, `PERIPH_RSTDIS0_USBOTG_BUS`, `PERIPH_RSTDIS0_POR_PICOPHY`, `PERIPH_RSTDIS0_USBOTG`, `PERIPH_RSTDIS0_USBOTG_32K`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 71 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS consumers use these macros in `resets` properties with a reset-controller phandle. The controller driver maps each ID to a reset line, register bit, bank-local offset, or firmware reset command.

## Risks
Reset IDs often map directly to hardware bits. A wrong value can assert the wrong reset or leave a block held in reset, and compilation will not catch the semantic error. Duplicate direct numeric values appear in 8 value slots, which may be valid across banks/namespaces but needs namespace-aware review.

## Test/build signals
A preprocessing smoke test should include this header and reference `PERIPH_RSTDIS0_MMC0`, `PERIPH_RSTDIS0_MMC1`, `PERIPH_RSTDIS0_MMC2`. Run `dtbs_check` for `resets` users and, where practical, assert/deassert representative lines through provider debug or probe paths. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
