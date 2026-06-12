# Research: sources/linux/drivers/thermal/ti-soc-thermal/omap5xxx-bandgap.h

## Purpose
This header defines OMAP5430 bandgap offsets, masks, ADC conversion limits, clock limits, and hot/cold/TSHUT threshold codes for GPU, MPU, and CORE thermal domains.

## Important APIs/Data Structures
It provides macros only. Register groups include domain-specific fuse, temp sensor, threshold, TSHUT, and DTEMP history registers plus common control/status registers. Bit masks cover SOC, TEMPSOFF, EOCZ, DTEMP, freeze, hot/cold masks, counter delay, thresholds, and status flags.

## Control Flow
There is no control flow in the header. `omap5-thermal-data.c` uses these macros to populate per-domain `temp_sensor_registers` and `temp_sensor_data`.

## Dependencies
The macros require `BIT()` availability from included kernel headers in consuming source files.

## Integration Points
The OMAP5430 descriptor and common bandgap driver depend on these constants for reading temperatures, freezing history buffers, setting thresholds, and handling TALERT/TShut behavior.

## Risks
The comment for `OMAP5430_FUSE_OPP_BGAP_CORE` says "MPU register offsets", likely a copy/paste label issue; the macro name and usage indicate CORE. Mislabeling can confuse maintenance even if compiled behavior is correct.

## Test/Build Signals
Build signal is successful OMAP5 descriptor compilation. Runtime signal is correct operation of all three domains, including freeze/history reads and hot/cold status handling.
