# Research: sources/linux/drivers/gpu/drm/radeon/r600_dpm.h

## Purpose

`r600_dpm.h` is the shared interface and constant set for R600-family dynamic power management. It defines default thresholds/timers, array sizes, temperature limits, DPM enums, exported threshold arrays, and prototypes for common DPM helpers implemented in `r600_dpm.c` and consumed by chip-specific Radeon power-management code.

## Important APIs/Data Structures

- Default macros such as `R600_ASI_DFLT`, `R600_BSP_DFLT`, `R600_UTC_DFLT_*`, `R600_DTC_DFLT_*`, `R600_VRC_DFLT`, voltage response defaults, SPLL timing defaults, MPLL timing defaults, and voltage step percentages provide common initialization values.
- Count macros define fixed table sizes: `R600_PM_NUMBER_OF_TC`, `R600_PM_NUMBER_OF_SCLKS`, `R600_PM_NUMBER_OF_MCLKS`, `R600_PM_NUMBER_OF_VOLTAGE_LEVELS`, and `R600_PM_NUMBER_OF_ACTIVITY_LEVELS`.
- `R600_TEMP_RANGE_MIN` and `R600_TEMP_RANGE_MAX` define thermal interrupt range defaults in millidegrees Celsius.
- `enum r600_power_level` names LOW, MEDIUM, HIGH, and CTXSW profile slots.
- `enum r600_td`, `enum r600_display_watermark`, and `enum r600_display_gap` define trend direction and display-watermark policy values.
- Function prototypes cover status printing, display timing, threshold math, power/clock/thermal toggles, register programming, voltage GPIO setup, profile programming, DPM start/stop, ATOM PowerPlay parsing/freeing, PCIe support selection, and lane encoding.

## Control Flow

As a header, this file has no runtime control flow. Its compile-time flow is a standard include guard, inclusion of `radeon.h`, macro and enum declarations, external declarations for default threshold arrays, function declarations, and `#endif`.

At runtime, the intended flow is that chip-specific DPM code includes this header, seeds hardware or private state from the default macros, calls parsing helpers to populate BIOS-derived dynamic state, programs clock/voltage/power-level registers through the declared helpers, and starts or stops DPM through `r600_start_dpm()` and `r600_stop_dpm()`.

## Dependencies

The header depends on `radeon.h` for `struct radeon_device`, `struct radeon_ps`, `enum radeon_int_thermal_type`, `enum radeon_pcie_gen`, integer typedefs, and related Radeon DPM types. The declared functions depend on register definitions from `r600d.h` and ATOM BIOS data types in implementation files, but those are not included directly here.

## Integration Points

This header is the contract between common R600 DPM helper code and family-specific implementations. It exports constants used to initialize hardware threshold tables and prototypes used by R600/R700 power-state setup code. It also exposes `r600_parse_extended_power_table()` and `r600_free_extended_power_table()` to lifecycle code that allocates and tears down DPM dynamic state.

## Risks

Because many constants encode hardware timing defaults, changing them can affect clock switching stability, voltage sequencing, fan behavior, and thermal response. The fixed count macros must match hardware register-table expectations and array definitions in `r600_dpm.c`. The power-level enum values are used as register profile indices after mapping in implementation code, so reordering them would silently change hardware programming. The temperature range comment indicates uncertainty, so downstream behavior should treat those defaults carefully.

## Test/Build Signals

Build signals include successful compilation of all DPM implementation files that include this header and no prototype drift against `r600_dpm.c`. Runtime signals are indirect: DPM init should parse and program tables without missing symbols, power-level transitions should use expected LOW/MEDIUM/HIGH/CTXSW slots, and thermal setup should use the defined min/max range. Static analysis should catch any mismatch between the declared threshold array sizes and the actual arrays.
