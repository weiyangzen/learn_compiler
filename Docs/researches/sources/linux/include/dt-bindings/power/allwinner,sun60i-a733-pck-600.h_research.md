# Research: sources/linux/include/dt-bindings/power/allwinner,sun60i-a733-pck-600.h

## Purpose
This header defines power-domain and power-controller binding constants: domain IDs, power-gate indexes, or performance-state levels for `allwinner,sun60i-a733-pck-600`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_POWER_SUN60I_A733_PCK600_H_`.
- Includes: none.
- Public macro surface: 11 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `PD` (11).
- Value shape: direct numeric assignments span `0` through `10`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `PD_VI`, `PD_DE_SYS`, `PD_VE_DEC`, `PD_VE_ENC`, `PD_NPU`, `PD_GPU_TOP`, `PD_GPU_CORE`, `PD_PCIE`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 11 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS consumers reference these macros in `power-domains` or performance-state properties. The `allwinner,sun60i-a733-pck-600` provider maps each value to a hardware power island, gate, RPM/RPMh resource, or firmware-managed domain.

## Risks
Power-domain IDs are positional ABI. Renumbering or reusing values can attach devices to the wrong domain or performance level, leading to probe or runtime power failures. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `PD_VI`, `PD_DE_SYS`, `PD_VE_DEC`. Run `dtbs_check` for `power-domains` users and verify provider registration exposes each referenced domain/performance level. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
