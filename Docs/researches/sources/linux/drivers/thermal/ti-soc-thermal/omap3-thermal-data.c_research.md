# Research: sources/linux/drivers/thermal/ti-soc-thermal/omap3-thermal-data.c

## Purpose
This file provides static OMAP34xx and OMAP36xx thermal descriptors for the common TI bandgap driver. These SoCs expose one MPU sensor and are marked unreliable.

## Important APIs/Data Structures
Exported descriptors are `omap34xx_data` and `omap36xx_data`. Each uses a `temp_sensor_registers` map, a `temp_sensor_data` clock-limit record, and an ADC-to-temperature table. OMAP34xx uses a 7-bit DTEMP mask; OMAP36xx uses an 8-bit DTEMP mask but both descriptors currently bound table indexes 0-127.

## Control Flow
There is only static initialization. The common bandgap driver selects the descriptor from OF match data, validates clocks, reads raw ADC values through these masks, converts them through the table, and exposes the sensor through `ti_thermal_expose_sensor()`.

## Dependencies
It depends on `ti-thermal.h` for gradient constants and glue callbacks, and `ti-bandgap.h` for descriptor types and feature bits.

## Integration Points
`ti-bandgap.c` references these descriptors under `CONFIG_OMAP3_THERMAL` for `"ti,omap34xx-bandgap"` and `"ti,omap36xx-bandgap"`.

## Risks
Both descriptors set `TI_BANDGAP_FEATURE_UNRELIABLE`, so policy decisions based on these readings should be conservative. The file comments note hardware advisories and sensor-placement limitations. OMAP36xx masks more raw values than the table range accepts, so out-of-range readings become conversion errors.

## Test/Build Signals
Build with `CONFIG_OMAP3_THERMAL`. Runtime signals include one thermal zone per device, warning about unreliable sensors, successful single-read conversion, and no unexpected thermal shutdowns from bogus ADC codes.
