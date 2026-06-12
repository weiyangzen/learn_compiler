# Research: sources/linux/drivers/thermal/broadcom/bcm2835_thermal.c

## Purpose
This driver supports BCM2835/BCM2836/BCM2837 thermal sensors using MMIO registers and exposes the sensor through thermal-of plus optional debugfs register dumps.

## Important APIs/Data Structures
`struct bcm2835_thermal_data` stores the thermal zone, mapped registers, clock, and SoC-specific maximum ADC value. Conversion helpers `bcm2835_thermal_adc2temp()` and `bcm2835_thermal_temp2adc()` translate between raw ADC and millicelsius using thermal-zone slope/offset.

## Control Flow
Probe matches the SoC data, maps registers, enables the clock, verifies the clock rate, registers zone 0, derives default slope/offset if absent, checks the critical trip, programs the hardware threshold, and enables the sensor. Remove disables the sensor. Debugfs exposes selected registers through `debugfs_reg32`.

## Dependencies
It uses platform MMIO, clocks, OF matching, thermal-of, min/max helpers, debugfs, and local hwmon thermal support.

## Integration Points
The driver consumes device-tree thermal-zone calibration, `critical` trips, and Broadcom-compatible strings. It integrates with hwmon sysfs and debugfs for observability.

## Risks
Incorrect clock rate handling or ADC threshold programming can prevent valid readings or thermal shutdown behavior. Critical trip conversion must stay inside the ADC range. Debugfs is diagnostic-only and should not become a dependency.

## Test/Build Signals
Build with `CONFIG_BCM2835_THERMAL`, `CONFIG_THERMAL_OF`, `CONFIG_HAS_IOMEM`, and optional debugfs. Runtime signals include a stable enabled clock, valid critical-trip retrieval, and changing temperature values under `/sys/class/thermal`.
