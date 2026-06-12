# Research: sources/linux/include/dt-bindings/power/owl-s700-powergate.h

## Purpose
This header defines power-domain and power-controller binding constants: domain IDs, power-gate indexes, or performance-state levels for `owl-s700-powergate`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `DT_BINDINGS_POWER_OWL_S700_POWERGATE_H`.
- Includes: none.
- Public macro surface: 8 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `S700` (8).
- Value shape: direct numeric assignments span `0` through `7`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `S700_PD_VDE`, `S700_PD_VCE_SI`, `S700_PD_USB2_1`, `S700_PD_HDE`, `S700_PD_DMA`, `S700_PD_DS`, `S700_PD_USB3`, `S700_PD_USB2_0`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 8 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS consumers reference these macros in `power-domains` or performance-state properties. The `owl-s700-powergate` provider maps each value to a hardware power island, gate, RPM/RPMh resource, or firmware-managed domain.

## Risks
Power-domain IDs are positional ABI. Renumbering or reusing values can attach devices to the wrong domain or performance level, leading to probe or runtime power failures. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `S700_PD_VDE`, `S700_PD_VCE_SI`, `S700_PD_USB2_1`. Run `dtbs_check` for `power-domains` users and verify provider registration exposes each referenced domain/performance level. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
