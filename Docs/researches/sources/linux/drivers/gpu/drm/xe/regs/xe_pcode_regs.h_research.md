# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_pcode_regs.h

## Purpose
This header defines PCODE-visible GT MMIO registers for package energy, RAPL limits, power SKU information, fan speeds, and BMG temperature readings.

## Important APIs/Data Structures
It provides PVC energy/power registers such as `PVC_GT0_PACKAGE_ENERGY_STATUS`, `PVC_GT0_PACKAGE_RAPL_LIMIT`, and `PVC_GT0_PACKAGE_POWER_SKU_UNIT`, plus BMG fan and temperature registers including `BMG_FAN_1_SPEED`, `BMG_VRAM_TEMPERATURE_N(n)`, `BMG_VRAM_TEMPERATURE`, and `BMG_PACKAGE_TEMPERATURE`. Temperature masks include `TEMP_MASK_VRAM_N` and `TEMP_SIGN_MASK`.

## Control Flow
No functions exist. Telemetry paths read these registers and apply masks/sign handling to produce power, fan, or temperature values.

## Dependencies
It includes `regs/xe_reg_defs.h`.

## Integration Points
The definitions support platform telemetry, power reporting, thermal monitoring, and management code for PVC and BMG-specific paths.

## Risks
Register availability is platform-specific; using PVC definitions on BMG or vice versa would return invalid telemetry. Signed temperature interpretation depends on correct use of `TEMP_SIGN_MASK`.

## Test/Build Signals
Compile coverage comes from telemetry users. Runtime signals include sane energy counters, fan speeds, and package/VRAM temperatures on supported platforms.
