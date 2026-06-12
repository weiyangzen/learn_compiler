# Research: sources/linux/include/dt-bindings/power/rockchip,rk3562-power.h

## Purpose
This header defines power-domain and power-controller binding constants: domain IDs, power-gate indexes, or performance-state levels for `rockchip,rk3562-power`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `__DT_BINDINGS_POWER_RK3562_POWER_H__`.
- Includes: none.
- Public macro surface: 17 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `RK3562` (17).
- Value shape: direct numeric assignments span `0` through `16`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `RK3562_PD_CPU_0`, `RK3562_PD_CPU_1`, `RK3562_PD_CPU_2`, `RK3562_PD_CPU_3`, `RK3562_PD_CORE_ALIVE`, `RK3562_PD_PMU`, `RK3562_PD_PMU_ALIVE`, `RK3562_PD_NPU`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 17 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS consumers reference these macros in `power-domains` or performance-state properties. The `rockchip,rk3562-power` provider maps each value to a hardware power island, gate, RPM/RPMh resource, or firmware-managed domain.

## Risks
Power-domain IDs are positional ABI. Renumbering or reusing values can attach devices to the wrong domain or performance level, leading to probe or runtime power failures. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `RK3562_PD_CPU_0`, `RK3562_PD_CPU_1`, `RK3562_PD_CPU_2`. Run `dtbs_check` for `power-domains` users and verify provider registration exposes each referenced domain/performance level. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
