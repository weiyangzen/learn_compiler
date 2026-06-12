# Research: sources/linux/include/dt-bindings/power/qcom,rpmhpd.h

## Purpose
This header defines power-domain and power-controller binding constants: domain IDs, power-gate indexes, or performance-state levels for `qcom,rpmhpd`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_POWER_QCOM_RPMHPD_H`.
- Includes: none.
- Public macro surface: 229 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `RPMH` (40), `RPMHPD` (23), `SA8775P` (17), `SC8280XP` (17), `SM8550` (14), `SM8350` (13).
- Value shape: direct numeric assignments span `0` through `480`; string constants: 0; alias constants: 7; expression constants: 0.
- Representative macros: `RPMHPD_CX`, `RPMHPD_CX_AO`, `RPMHPD_EBI`, `RPMHPD_GFX`, `RPMHPD_LCX`, `RPMHPD_LMX`, `RPMHPD_MMCX`, `RPMHPD_MMCX_AO`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 229 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS consumers reference these macros in `power-domains` or performance-state properties. The `qcom,rpmhpd` provider maps each value to a hardware power island, gate, RPM/RPMh resource, or firmware-managed domain.

## Risks
Power-domain IDs are positional ABI. Renumbering or reusing values can attach devices to the wrong domain or performance level, leading to probe or runtime power failures. Duplicate direct numeric values appear in 17 value slots, which may be valid across banks/namespaces but needs namespace-aware review.

## Test/build signals
A preprocessing smoke test should include this header and reference `RPMHPD_CX`, `RPMHPD_CX_AO`, `RPMHPD_EBI`. Run `dtbs_check` for `power-domains` users and verify provider registration exposes each referenced domain/performance level. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
