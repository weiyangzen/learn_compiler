# Research: sources/linux/include/dt-bindings/power/tegra194-powergate.h

## Purpose
This header defines power-domain and power-controller binding constants: domain IDs, power-gate indexes, or performance-state levels for `tegra194-powergate`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `__ABI_MACH_T194_POWERGATE_T194_H_`.
- Includes: none.
- Public macro surface: 27 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `TEGRA194` (27).
- Value shape: direct numeric assignments span `1` through `27`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `TEGRA194_POWER_DOMAIN_AUD`, `TEGRA194_POWER_DOMAIN_DISP`, `TEGRA194_POWER_DOMAIN_DISPB`, `TEGRA194_POWER_DOMAIN_DISPC`, `TEGRA194_POWER_DOMAIN_ISPA`, `TEGRA194_POWER_DOMAIN_NVDECA`, `TEGRA194_POWER_DOMAIN_NVJPG`, `TEGRA194_POWER_DOMAIN_NVENCA`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 27 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS consumers reference these macros in `power-domains` or performance-state properties. The `tegra194-powergate` provider maps each value to a hardware power island, gate, RPM/RPMh resource, or firmware-managed domain.

## Risks
Power-domain IDs are positional ABI. Renumbering or reusing values can attach devices to the wrong domain or performance level, leading to probe or runtime power failures. Duplicate direct numeric values appear in 1 value slots, which may be valid across banks/namespaces but needs namespace-aware review.

## Test/build signals
A preprocessing smoke test should include this header and reference `TEGRA194_POWER_DOMAIN_AUD`, `TEGRA194_POWER_DOMAIN_DISP`, `TEGRA194_POWER_DOMAIN_DISPB`. Run `dtbs_check` for `power-domains` users and verify provider registration exposes each referenced domain/performance level. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
