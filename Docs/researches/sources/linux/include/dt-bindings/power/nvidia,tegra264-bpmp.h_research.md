# Research: sources/linux/include/dt-bindings/power/nvidia,tegra264-bpmp.h

## Purpose
This header defines power-domain and power-controller binding constants: domain IDs, power-gate indexes, or performance-state levels for `nvidia,tegra264-bpmp`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `DT_BINDINGS_POWER_NVIDIA_TEGRA264_BPMP_H`.
- Includes: none.
- Public macro surface: 15 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `TEGRA264` (15).
- Value shape: direct numeric assignments span `1` through `22`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `TEGRA264_POWER_DOMAIN_DISP`, `TEGRA264_POWER_DOMAIN_AUD`, `TEGRA264_POWER_DOMAIN_XUSB_SS`, `TEGRA264_POWER_DOMAIN_XUSB_DEV`, `TEGRA264_POWER_DOMAIN_XUSB_HOST`, `TEGRA264_POWER_DOMAIN_MGBE0`, `TEGRA264_POWER_DOMAIN_MGBE1`, `TEGRA264_POWER_DOMAIN_MGBE2`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 15 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS consumers reference these macros in `power-domains` or performance-state properties. The `nvidia,tegra264-bpmp` provider maps each value to a hardware power island, gate, RPM/RPMh resource, or firmware-managed domain.

## Risks
Power-domain IDs are positional ABI. Renumbering or reusing values can attach devices to the wrong domain or performance level, leading to probe or runtime power failures. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `TEGRA264_POWER_DOMAIN_DISP`, `TEGRA264_POWER_DOMAIN_AUD`, `TEGRA264_POWER_DOMAIN_XUSB_SS`. Run `dtbs_check` for `power-domains` users and verify provider registration exposes each referenced domain/performance level. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
