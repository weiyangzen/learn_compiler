# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_mchbar_regs.h

## Purpose
This header defines mirrored MCHBAR package power, energy, temperature, and RAPL limit registers exposed through graphics MMIO space.

## Important APIs/Data Structures
It defines `MCHBAR_MIRROR_BASE_SNB` and register macros for `PCU_CR_PACKAGE_POWER_SKU`, `PCU_CR_PACKAGE_POWER_SKU_UNIT`, `PCU_CR_PACKAGE_ENERGY_STATUS`, `PCU_CR_PACKAGE_TEMPERATURE`, and `PCU_CR_PACKAGE_RAPL_LIMIT`. Bit fields include package TDP/min/max power, power/energy/time units, temperature, and power limit value/enabled/time fields.

## Control Flow
No functions exist. Runtime telemetry or power-control code reads register values and applies the masks to decode package energy, thermal state, and RAPL limits.

## Dependencies
It includes `regs/xe_reg_defs.h` for typed register and bit-field helpers.

## Integration Points
The definitions feed power management, telemetry, sysfs/debug reporting, or platform monitoring code that needs package-level power data from the mirrored MCHBAR region.

## Risks
Field widths are hardware-specific. Misinterpreting unit masks can produce incorrect power/energy conversions or bad RAPL limit programming.

## Test/Build Signals
Build inclusion validates macro definitions. Runtime signals are plausible package power, energy, temperature, and limit readings on platforms exposing this mirror.
