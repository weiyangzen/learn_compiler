# Research: sources/linux/drivers/thermal/ti-soc-thermal/omap4-thermal-data.c

## Purpose
This file describes OMAP4430, OMAP4460, and OMAP4470 thermal sensor data for the TI bandgap driver. It maps hardware registers and ADC conversion tables into common `ti_bandgap_data` descriptors.

## Important APIs/Data Structures
Exported descriptors are `omap4430_data`, `omap4460_data`, and `omap4470_data`. OMAP4430 has a simple MPU sensor with continuous-mode-only behavior. OMAP4460/4470 share the larger ADC table and include TALERT, TSHUT, counter, power switch, and clock-control features.

## Control Flow
Static descriptors are selected by `ti-bandgap.c` OF matching. Probe uses feature flags to enable power, program counters, set TALERT/TSHUT thresholds, configure continuous mode, register CPU cooling, expose a thermal zone, and hook report callbacks for alert interrupts.

## Dependencies
It depends on `ti-thermal.h`, `ti-bandgap.h`, and `omap4xxx-bandgap.h` for register offsets, masks, thresholds, gradient constants, and callback declarations.

## Integration Points
The descriptors integrate with `ti_thermal_expose_sensor()`, `ti_thermal_remove_sensor()`, `ti_thermal_report_sensor_temperature()`, and CPU cooling registration. The common driver references them under `CONFIG_OMAP4_THERMAL`.

## Risks
OMAP4430 is marked `CONT_MODE_ONLY`, so forcing unsupported single-shot behavior could hang the sensor. OMAP4460/4470 rely on correct GPIO/IRQ setup for TSHUT and TALERT. The OMAP4470 descriptor reuses OMAP4460 registers/table with different hotspot gradient constants.

## Test/Build Signals
Build with `CONFIG_OMAP4_THERMAL`. Runtime signals include successful CPU thermal zone exposure, CPU cooling registration, alert interrupt updates, and correct ADC conversion over the configured OMAP4460 range.
