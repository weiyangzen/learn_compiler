# Research: sources/linux/drivers/thermal/ti-soc-thermal/omap4xxx-bandgap.h

## Purpose
This header defines OMAP4430 and OMAP4460/4470 bandgap register offsets, bit masks, ADC ranges, clock limits, and thermal alert/shutdown thresholds.

## Important APIs/Data Structures
It contains only macros. OMAP4430 macros cover fuse and temp sensor control fields, including temperature-off, shutdown, continuous mode, SOC, EOCZ, and DTEMP. OMAP4460 macros add control, counter, threshold, TSHUT, and status registers with masks for hot/cold events.

## Control Flow
The header has no executable logic. `omap4-thermal-data.c` maps these constants into descriptors consumed by `ti-bandgap.c`.

## Dependencies
It assumes kernel bit macros such as `BIT()` are available through including source context.

## Integration Points
The constants are used by OMAP4 descriptor initializers for `struct temp_sensor_registers` and `struct temp_sensor_data`.

## Risks
The OMAP4430 ADC range intentionally excludes out-of-TRM values to avoid bogus shutdowns; altering it can reintroduce false thermal actions. OMAP4460 TSHUT thresholds are ADC codes rather than millidegrees, so unit confusion is a risk.

## Test/Build Signals
Build signal is successful OMAP4 descriptor compilation. Runtime signal is correct register access for OMAP4430 single sensor and OMAP4460/4470 alert, shutdown, and counter programming.
