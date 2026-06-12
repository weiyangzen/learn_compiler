# Research: sources/linux/drivers/thermal/ti-soc-thermal/dra752-bandgap.h

## Purpose
This header defines DRA752 bandgap register offsets, bit masks, ADC limits, clock limits, and alert thresholds used by the DRA752 thermal descriptor.

## Important APIs/Data Structures
It does not declare functions or structs; its important data is macro definitions for five domains: MPU, GPU, CORE, DSPEVE, and IVA. Common macros include control/status offsets, freeze bits, hot/cold masks, DTEMP masks, threshold masks, `DRA752_ADC_START_VALUE`, and `DRA752_ADC_END_VALUE`.

## Control Flow
The header contributes constants consumed by descriptor initializers in `dra752-thermal-data.c`. Runtime control flow occurs in `ti-bandgap.c`, which uses these offsets and masks through `struct temp_sensor_registers`.

## Dependencies
The macros use `BIT()` and assume inclusion after kernel bit macro definitions are available through surrounding source includes.

## Integration Points
`dra752-thermal-data.c` maps these macros into per-sensor `temp_sensor_registers` and `temp_sensor_data`, which are then exposed through `dra752_data`.

## Risks
Incorrect offsets or masks can corrupt unrelated control registers or misread temperatures. DSPEVE/IVA use the second control/status register block while MPU/GPU/CORE use the first, so copy-paste errors are high impact.

## Test/Build Signals
Build signal is descriptor compilation. Runtime signals are valid DRA752 temperature readings, alert interrupts from all five domains, and sane ADC-to-temperature conversion across the 540-945 range.
