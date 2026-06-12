# Research: sources/linux/drivers/mfd/atmel-smc.c

## Purpose
Provides exported helper functions for configuring Atmel Static Memory Controller chip-select timing registers. It is not a probing MFD parent; it is a shared library for SMC/HSMC consumers.

## Important APIs/Data Structures
- `atmel_smc_cs_conf_init()` clears a `struct atmel_smc_cs_conf`.
- `atmel_smc_cs_conf_set_timing()`, `_set_setup()`, `_set_pulse()`, and `_set_cycle()` encode cycle counts into hardware bitfield formats.
- `atmel_smc_cs_conf_apply()` and `atmel_hsmc_cs_conf_apply()` write completed configs to SMC or HSMC layouts.
- `atmel_smc_cs_conf_get()` and `atmel_hsmc_cs_conf_get()` read current hardware settings.
- `atmel_hsmc_get_reg_layout()` maps compatible strings to HSMC timing-register layout data.

## Control Flow
Consumers initialize a config, set individual timing/setup/pulse/cycle fields, optionally tolerate `-ERANGE` saturation, and apply the config through a regmap. Retrieval helpers read current registers into the same structure. Layout lookup distinguishes legacy SMC from SAMA5 HSMC variants.

## Dependencies
Depends on regmap, OF matching, exported symbols, and field/register macros from `linux/mfd/syscon/atmel-smc.h`.

## Integration Points
NAND, memory, or bus drivers can use these helpers after obtaining a syscon/regmap for the SMC block. The helpers centralize encoding formulas that otherwise would be duplicated in consumers.

## Risks
The setters return `-ERANGE` while still saturating fields, so callers must decide whether saturated timing is acceptable. Shift validation is strict; wrong shift constants return `-EINVAL`. Applying a config writes multiple registers without rollback.

## Test/Build Signals
Build consumers that link the exported symbols. Unit-style validation can exercise encoding boundaries and invalid shifts; hardware validation should read back applied SMC/HSMC registers and confirm memory timing behavior.
