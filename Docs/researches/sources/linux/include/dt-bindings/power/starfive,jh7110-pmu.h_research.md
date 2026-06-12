# Research: sources/linux/include/dt-bindings/power/starfive,jh7110-pmu.h

## Purpose
This header defines power-domain and power-controller binding constants: domain IDs, power-gate indexes, or performance-state levels for `starfive,jh7110-pmu`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `__DT_BINDINGS_POWER_JH7110_POWER_H__`.
- Includes: none.
- Public macro surface: 9 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `JH7110` (9).
- Value shape: direct numeric assignments span `0` through `6`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `JH7110_PD_SYSTOP`, `JH7110_PD_CPU`, `JH7110_PD_GPUA`, `JH7110_PD_VDEC`, `JH7110_PD_VOUT`, `JH7110_PD_ISP`, `JH7110_PD_VENC`, `JH7110_AON_PD_DPHY_TX`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 9 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS consumers reference these macros in `power-domains` or performance-state properties. The `starfive,jh7110-pmu` provider maps each value to a hardware power island, gate, RPM/RPMh resource, or firmware-managed domain.

## Risks
Power-domain IDs are positional ABI. Renumbering or reusing values can attach devices to the wrong domain or performance level, leading to probe or runtime power failures. Duplicate direct numeric values appear in 2 value slots, which may be valid across banks/namespaces but needs namespace-aware review.

## Test/build signals
A preprocessing smoke test should include this header and reference `JH7110_PD_SYSTOP`, `JH7110_PD_CPU`, `JH7110_PD_GPUA`. Run `dtbs_check` for `power-domains` users and verify provider registration exposes each referenced domain/performance level. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
