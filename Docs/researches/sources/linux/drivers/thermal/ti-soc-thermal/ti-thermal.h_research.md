# Research: sources/linux/drivers/thermal/ti-soc-thermal/ti-thermal.h

## Purpose
This header defines TI thermal glue constants and callback declarations used by TI bandgap descriptors and common thermal integration code.

## Important APIs/Data Structures
It defines gradient slope/constant macros for OMAP4, OMAP5, and DRA752, generic OMAP trip temperatures, trip count/step, and `FAST_TEMP_MONITORING_RATE`. It declares sensor exposure/removal/report and CPU cooling registration callbacks, with inline stubs when `CONFIG_TI_THERMAL` is disabled.

## Control Flow
With `CONFIG_TI_THERMAL`, descriptors link to real callbacks in `ti-thermal-common.c`. Without it, callbacks return success or no-op defaults, letting bandgap code compile without exposing thermal-framework glue.

## Dependencies
It includes `ti-bandgap.h` and depends on `CONFIG_TI_THERMAL` for real callback availability.

## Integration Points
SoC descriptor files include this header for gradient constants and to assign callback pointers inside `struct ti_temp_sensor` and `struct ti_bandgap_data`.

## Risks
Disabled stubs can make probe appear successful while no thermal zones or cooling devices are exposed. Gradient constants affect reported hotspot temperatures, so updates must be hardware-calibrated.

## Test/Build Signals
Build with `CONFIG_TI_THERMAL=y` and disabled. Runtime signal with it enabled is thermal-zone exposure and CPU cooling registration; with it disabled, common bandgap hardware may initialize without thermal-framework surfaces.
