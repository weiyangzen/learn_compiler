# Research: sources/linux/include/dt-bindings/power/qcom-rpmpd.h

## Purpose
This header defines power-domain and power-controller binding constants: domain IDs, power-gate indexes, or performance-state levels for `qcom-rpmpd`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_POWER_QCOM_RPMPD_H`.
- Includes: `dt-bindings/power/qcom,rpmhpd.h`.
- Public macro surface: 156 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `RPM` (12), `RPMPD` (11), `MSM8998` (10), `SDM660` (10), `SM6375` (10), `MSM8939` (8).
- Value shape: direct numeric assignments span `0` through `512`; string constants: 0; alias constants: 66; expression constants: 0.
- Representative macros: `RPMPD_VDDCX`, `RPMPD_VDDCX_AO`, `RPMPD_VDDCX_VFC`, `RPMPD_VDDCX_VFL`, `RPMPD_VDDMX`, `RPMPD_VDDMX_AO`, `RPMPD_VDDMX_VFL`, `RPMPD_SSCCX`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 156 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
Direct includes: `dt-bindings/power/qcom,rpmhpd.h`. Consumers need those headers on the include path before preprocessing can expand this file.

## Integration points
DTS consumers reference these macros in `power-domains` or performance-state properties. The `qcom-rpmpd` provider maps each value to a hardware power island, gate, RPM/RPMh resource, or firmware-managed domain.

## Risks
Power-domain IDs are positional ABI. Renumbering or reusing values can attach devices to the wrong domain or performance level, leading to probe or runtime power failures. Duplicate direct numeric values appear in 10 value slots, which may be valid across banks/namespaces but needs namespace-aware review.

## Test/build signals
A preprocessing smoke test should include this header and reference `RPMPD_VDDCX`, `RPMPD_VDDCX_AO`, `RPMPD_VDDCX_VFC`. Run `dtbs_check` for `power-domains` users and verify provider registration exposes each referenced domain/performance level. Direct include dependencies should also be covered.
