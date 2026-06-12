# Research: sources/linux/arch/arm/mach-omap2/prm44xx_54xx.h

## Purpose
This shared header exposes common OMAP4/OMAP5 PRM helper prototypes and the public init entry point for the OMAP4-style PRM backend.

## Important APIs/data structures
- `omap4_prm_vcvp_read()`, `omap4_prm_vcvp_write()`, and `omap4_prm_vcvp_rmw()` are public VCVP accessors.
- `omap44xx_prm_init()` is the backend init function reused for OMAP4, OMAP5, DRA7, and AM43xx device-tree matches.

## Control flow
Boot-time common PRM init selects a per-SoC `struct omap_prcm_init_data` and calls `omap44xx_prm_init()`. Voltage code can then use the VCVP accessor API exported here.

## Dependencies
- Included by OMAP4/5-family PRM headers and callers that need the VCVP interface.
- Implemented by `prm44xx.c`.

## Integration points
- `prm_common.c` references `omap44xx_prm_init()` via the per-SoC init-data tables.
- Voltage/VP code can use the exported VCVP helpers after PRM device-instance discovery.

## Risks
- The shared interface hides important family-specific runtime adaptations, especially for AM43xx and voltage-feature availability.
- VCVP accessors return zero/no-op when the PRM device instance is unknown, so early callers may fail silently.

## Test/build signals
- Build signal is successful linkage of the externs.
- Runtime signal through correct backend selection and voltage-register access where supported.
