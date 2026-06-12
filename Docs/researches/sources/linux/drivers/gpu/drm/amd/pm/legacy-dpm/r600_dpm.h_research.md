# Research: sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/r600_dpm.h

## Purpose

`r600_dpm.h` defines legacy R600-family DPM defaults, limits, temperature bounds, fan-control mode IDs, and small enumerations used by older Radeon/AMDGPU DPM code. In this listed subset it is independent of the Kaveri files, but it represents the shared legacy style of encoding hardware policy defaults and power-level concepts in headers.

## Important APIs/Data Structures

- `R600_*_DFLT` macros provide default timing, ramping, voltage response, step, PLL, VCO, and clock-gating values for R600-era DPM programming.
- `R600_PM_NUMBER_OF_*` macros define table capacities for thermal controller entries, SCLKs, MCLKs, voltage levels, and activity levels.
- `R600_TEMP_RANGE_MIN` and `R600_TEMP_RANGE_MAX` define millidegree thermal bounds similar in shape to Kaveri's thermal range macros.
- `FDO_PWM_MODE_STATIC` and `FDO_PWM_MODE_STATIC_RPM` identify static fan PWM/RPM modes.
- `enum r600_power_level` names low, medium, high, and context-switch levels.
- `enum r600_td` names thermal direction modes.
- `enum r600_display_watermark` and `enum r600_display_gap` define display-watermark and display-gap behavior.

## Control Flow

The header itself has no executable flow. Its constants and enums are meant to be consumed by R600 DPM implementation code when constructing tables, programming registers, and selecting display or thermal behavior.

## Dependencies

This header has no includes and depends only on basic C preprocessing. Consumers supply whatever register or driver context is needed to use the constants.

## Integration Points

Within this work item, `r600_dpm.h` does not directly integrate with `kv_dpm.c`, `kv_smc.c`, or `legacy_dpm.c`. Conceptually it parallels `kv_dpm.h` by providing ASIC-family-specific constants for the legacy DPM subsystem. Any R600 DPM C file would include it to get default values and enum names.

## Risks

- Many defaults are hardware-tuned magic numbers; changing them without hardware validation can affect stability, power, thermals, or display timing.
- The temperature range macros are marked with a question comment, suggesting inherited uncertainty about bounds.
- Indentation in `enum r600_display_gap` differs from the surrounding file, but this is cosmetic unless style checks are enforced.
- Because the header lacks type or function declarations, misuse is most likely semantic: applying an R600 default to the wrong generation or table field.

## Test/Build Signals

Build signals are limited to include compatibility and enum/macro name use by consumers. Runtime validation would come from the R600 DPM implementation: successful table programming, stable clock transitions, correct fan mode behavior, and thermal interrupt thresholds respecting `R600_TEMP_RANGE_MIN` and `R600_TEMP_RANGE_MAX`.
