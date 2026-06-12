# Research: sources/linux/drivers/thermal/ti-soc-thermal/dra752-thermal-data.c

## Purpose
This file provides the static DRA752 thermal descriptor consumed by the common TI bandgap driver. It describes five sensor domains, their register maps, thresholds, clock limits, and ADC-to-millidegree conversion table.

## Important APIs/Data Structures
The exported descriptor is `const struct ti_bandgap_data dra752_data`. Local `struct temp_sensor_registers` instances cover CORE, IVA, MPU, DSPEVE, and GPU. Local `struct temp_sensor_data` instances define hot/cold alert ADC thresholds and clock limits. `dra752_adc_to_temp[]` maps ADC values 540-945 to millidegrees Celsius.

## Control Flow
There is no executable control flow beyond static initialization. At probe, `ti-bandgap.c` selects `dra752_data` by compatible string and uses each sensor descriptor to program registers, read ADC values, handle alerts, and expose thermal zones.

## Dependencies
It depends on `ti-thermal.h`, `ti-bandgap.h`, and `dra752-bandgap.h`. It references common callbacks such as `ti_thermal_expose_sensor`, `ti_thermal_remove_sensor`, and CPU cooling registration for the MPU domain.

## Integration Points
The descriptor is referenced by `of_ti_bandgap_match[]` under `CONFIG_DRA752_THERMAL`. DRA752 enables freeze, TALERT, counter-delay, history-buffer, and errata 814 handling in the common driver.

## Risks
The descriptor sets `mask_counter_delay_mask` for IVA/DSPEVE to the CTRL_1 counter-delay mask even though those domains use CTRL_2 for other fields; this depends on hardware layout and is worth regression testing. Missing `report_temperature` means TALERT handling in common code will not schedule a thermal-zone update for DRA752.

## Test/Build Signals
Build with `CONFIG_DRA752_THERMAL`. Runtime signals include five registered thermal zones, valid readings from each domain, functioning history-buffer trend reads, and DRA752 errata 814 double-read behavior during temperature sampling.
