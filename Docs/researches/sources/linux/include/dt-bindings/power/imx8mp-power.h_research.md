# Research: sources/linux/include/dt-bindings/power/imx8mp-power.h

## Purpose
This header defines power-domain and power-controller binding constants: domain IDs, power-gate indexes, or performance-state levels for `imx8mp-power`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `__DT_BINDINGS_IMX8MP_POWER_DOMAIN_POWER_H__`.
- Includes: none.
- Public macro surface: 45 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `IMX8MP` (45).
- Value shape: direct numeric assignments span `0` through `18`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `IMX8MP_POWER_DOMAIN_MIPI_PHY1`, `IMX8MP_POWER_DOMAIN_PCIE_PHY`, `IMX8MP_POWER_DOMAIN_USB1_PHY`, `IMX8MP_POWER_DOMAIN_USB2_PHY`, `IMX8MP_POWER_DOMAIN_MLMIX`, `IMX8MP_POWER_DOMAIN_AUDIOMIX`, `IMX8MP_POWER_DOMAIN_GPU2D`, `IMX8MP_POWER_DOMAIN_GPUMIX`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 45 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS consumers reference these macros in `power-domains` or performance-state properties. The `imx8mp-power` provider maps each value to a hardware power island, gate, RPM/RPMh resource, or firmware-managed domain.

## Risks
Power-domain IDs are positional ABI. Renumbering or reusing values can attach devices to the wrong domain or performance level, leading to probe or runtime power failures. Duplicate direct numeric values appear in 9 value slots, which may be valid across banks/namespaces but needs namespace-aware review.

## Test/build signals
A preprocessing smoke test should include this header and reference `IMX8MP_POWER_DOMAIN_MIPI_PHY1`, `IMX8MP_POWER_DOMAIN_PCIE_PHY`, `IMX8MP_POWER_DOMAIN_USB1_PHY`. Run `dtbs_check` for `power-domains` users and verify provider registration exposes each referenced domain/performance level. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
