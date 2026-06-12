# Research: sources/linux/include/dt-bindings/power/summit,smb347-charger.h

## Purpose
This header defines power-domain and power-controller binding constants: domain IDs, power-gate indexes, or performance-state levels for `summit,smb347-charger`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_SMB347_CHARGER_H`.
- Includes: none.
- Public macro surface: 8 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `SMB3XX` (8).
- Value shape: direct numeric assignments span `0` through `2`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `SMB3XX_SOFT_TEMP_COMPENSATE_NONE`, `SMB3XX_SOFT_TEMP_COMPENSATE_CURRENT`, `SMB3XX_SOFT_TEMP_COMPENSATE_VOLTAGE`, `SMB3XX_CHG_ENABLE_SW`, `SMB3XX_CHG_ENABLE_PIN_ACTIVE_LOW`, `SMB3XX_CHG_ENABLE_PIN_ACTIVE_HIGH`, `SMB3XX_SYSOK_INOK_ACTIVE_LOW`, `SMB3XX_SYSOK_INOK_ACTIVE_HIGH`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 8 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS consumers reference these macros in `power-domains` or performance-state properties. The `summit,smb347-charger` provider maps each value to a hardware power island, gate, RPM/RPMh resource, or firmware-managed domain.

## Risks
Power-domain IDs are positional ABI. Renumbering or reusing values can attach devices to the wrong domain or performance level, leading to probe or runtime power failures. Duplicate direct numeric values appear in 3 value slots, which may be valid across banks/namespaces but needs namespace-aware review.

## Test/build signals
A preprocessing smoke test should include this header and reference `SMB3XX_SOFT_TEMP_COMPENSATE_NONE`, `SMB3XX_SOFT_TEMP_COMPENSATE_CURRENT`, `SMB3XX_SOFT_TEMP_COMPENSATE_VOLTAGE`. Run `dtbs_check` for `power-domains` users and verify provider registration exposes each referenced domain/performance level. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
