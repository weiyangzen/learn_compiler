# Research: sources/linux/drivers/thermal/ti-soc-thermal/omap5-thermal-data.c

## Purpose
This file provides OMAP5430 thermal descriptors for the common TI bandgap driver. It describes MPU, GPU, and CORE sensors with register maps, thresholds, clock limits, gradients, and ADC conversion data.

## Important APIs/Data Structures
The exported descriptor is `omap5430_data`. Local register descriptors are `omap5430_mpu_temp_sensor_registers`, `omap5430_gpu_temp_sensor_registers`, and `omap5430_core_temp_sensor_registers`. The conversion table `omap5430_adc_to_temp[]` maps ADC codes 540-945 to millidegrees Celsius.

## Control Flow
There is no active logic in this file. At runtime the common driver uses feature flags for TSHUT config, freeze bit, TALERT, counter delay, and history buffer, then registers zones and report callbacks based on the descriptor.

## Dependencies
It depends on `ti-thermal.h`, `ti-bandgap.h`, and `omap5xxx-bandgap.h`. It references `ti_thermal_expose_sensor()`, `ti_thermal_remove_sensor()`, `ti_thermal_report_sensor_temperature()`, and CPU cooling callbacks for the MPU sensor.

## Integration Points
`ti-bandgap.c` selects `omap5430_data` for `"ti,omap5430-bandgap"` when `CONFIG_OMAP5_THERMAL` is enabled. Thermal glue uses domain names `cpu`, `gpu`, and `core`.

## Risks
Only the MPU descriptor registers CPU cooling; GPU and CORE are exposed as sensors without cooling callbacks. Trend computation depends on history-buffer and freeze-bit fields being correct. ADC table range and threshold codes must remain aligned with hardware TRM values.

## Test/Build Signals
Build with `CONFIG_OMAP5_THERMAL`. Runtime signals include three thermal zones, TALERT-triggered updates, valid trend readings, and no out-of-range conversion failures across expected ADC values.
