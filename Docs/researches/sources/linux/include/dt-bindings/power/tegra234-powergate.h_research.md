# Research: sources/linux/include/dt-bindings/power/tegra234-powergate.h

## Purpose
This header defines power-domain and power-controller binding constants: domain IDs, power-gate indexes, or performance-state levels for `tegra234-powergate`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `__ABI_MACH_T234_POWERGATE_T234_H_`.
- Includes: none.
- Public macro surface: 31 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `TEGRA234` (31).
- Value shape: no direct numeric-only assignments were parsed; string constants: 0; alias constants: 0; expression constants: 31.
- Representative macros: `TEGRA234_POWER_DOMAIN_OFA`, `TEGRA234_POWER_DOMAIN_AUD`, `TEGRA234_POWER_DOMAIN_DISP`, `TEGRA234_POWER_DOMAIN_PCIEX8A`, `TEGRA234_POWER_DOMAIN_PCIEX4A`, `TEGRA234_POWER_DOMAIN_PCIEX4BA`, `TEGRA234_POWER_DOMAIN_PCIEX4BB`, `TEGRA234_POWER_DOMAIN_PCIEX1A`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 31 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS consumers reference these macros in `power-domains` or performance-state properties. The `tegra234-powergate` provider maps each value to a hardware power island, gate, RPM/RPMh resource, or firmware-managed domain.

## Risks
Power-domain IDs are positional ABI. Renumbering or reusing values can attach devices to the wrong domain or performance level, leading to probe or runtime power failures. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `TEGRA234_POWER_DOMAIN_OFA`, `TEGRA234_POWER_DOMAIN_AUD`, `TEGRA234_POWER_DOMAIN_DISP`. Run `dtbs_check` for `power-domains` users and verify provider registration exposes each referenced domain/performance level. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
