# Research: sources/linux/include/dt-bindings/power/amlogic,c3-pwrc.h

## Purpose
This header defines power-domain and power-controller binding constants: domain IDs, power-gate indexes, or performance-state levels for `amlogic,c3-pwrc`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_AMLOGIC_C3_POWER_H`.
- Includes: none.
- Public macro surface: 15 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `PWRC` (15).
- Value shape: direct numeric assignments span `0` through `14`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `PWRC_C3_NNA_ID`, `PWRC_C3_AUDIO_ID`, `PWRC_C3_RESV_SEC_ID`, `PWRC_C3_SDIOA_ID`, `PWRC_C3_EMMC_ID`, `PWRC_C3_USB_COMB_ID`, `PWRC_C3_SDCARD_ID`, `PWRC_C3_ETH_ID`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 15 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS consumers reference these macros in `power-domains` or performance-state properties. The `amlogic,c3-pwrc` provider maps each value to a hardware power island, gate, RPM/RPMh resource, or firmware-managed domain.

## Risks
Power-domain IDs are positional ABI. Renumbering or reusing values can attach devices to the wrong domain or performance level, leading to probe or runtime power failures. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `PWRC_C3_NNA_ID`, `PWRC_C3_AUDIO_ID`, `PWRC_C3_RESV_SEC_ID`. Run `dtbs_check` for `power-domains` users and verify provider registration exposes each referenced domain/performance level. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
