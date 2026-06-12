# Research: sources/linux/arch/arm/mach-omap2/pmic-cpcap.c

## Purpose
Implements OMAP4 PMIC registration for Motorola CPCAP-based boards, including regulator-specific VSEL conversion logic for CPCAP, MAX8952, and FAN53550x devices.

## Important APIs/Data Structures
- Conversion helpers translate between VSEL encodings and microvolts for CPCAP, MAX8952, FAN535503, and FAN535508 regulators.
- PMIC descriptors: `omap_cpcap_core`, `omap_cpcap_iva`, `omap443x_max8952_mpu`, `omap4_fan_core`, and `omap4_fan_iva`.
- Public hook `omap4_cpcap_init()` registers PMICs with OMAP voltage domains.
- `cpcap_late_init()` adjusts voltage-controller signaling for retention on matching systems.

## Control Flow
- `omap4_cpcap_init()` returns `-ENODEV` unless a `"motorola,cpcap"` node exists.
- It always registers the MAX8952-backed MPU rail, then selects either CPCAP or FAN regulators for CORE/IVA based on board compatibility (`motorola,droid-bionic`).
- `cpcap_late_init()` runs as an OMAP late initcall and sets PMIC signaling to retention for supported OMAP44xx variants.

## Dependencies
- Depends on the OMAP voltage framework, DT compatible-node lookup, `vc.h` voltage-controller hooks, and shared PM constants from `pm.h`.

## Integration Points
- Called from the common PM late-init sequence in `pm.c`.
- Mutually exclusive with the TWL-based OMAP4 PMIC path in `omap_twl.c`.

## Risks
- Board compatibility decides which PMIC mapping registers, so DT mismatches can install the wrong regulator behavior.
- Voltage-conversion helpers silently clamp or mask values; this is pragmatic but can hide marginal configuration mistakes.

## Test/Build Signals
- Build signal is successful compilation when `CONFIG_MFD_CPCAP` is enabled.
- Runtime signals are correct PMIC registration, stable DVFS, and successful suspend/retention behavior on CPCAP-based Motorola OMAP4 devices.
