# Research: sources/linux/drivers/thermal/imx_thermal.c

## Purpose
This legacy Freescale/NXP i.MX thermal driver supports i.MX6Q, i.MX6SX, and i.MX7D TEMPMON hardware. It configures calibration, passive/critical trips, optional cpufreq cooling, alarm IRQs, and runtime PM.

## Important APIs/Data Structures
`struct thermal_soc_data` holds SoC-specific register offsets, bitfields, and conversion constants. `struct imx_thermal_data` stores cpufreq cooling state, thermal zone, regmap, clock, IRQ state, calibration data, and temperatures. The driver defines two trips: passive and critical.

## Control Flow
Probe obtains the TEMPMON syscon regmap, loads SoC data, clears initial alarm state, reads calibration from nvmem or legacy OCOTP syscon, powers/configures the sensor, registers legacy cpufreq cooling if needed, enables the thermal clock, registers the thermal zone with trips, configures measurement frequency and alarm/panic thresholds, enables runtime PM, enables the zone, and requests a threaded alarm IRQ. Temperature reads resume the device, read raw sensor data, convert it, adjust alarm thresholds for i.MX6Q, and re-enable the IRQ when safe. Suspend/resume disable and re-enable the zone around runtime PM.

## Dependencies
The file depends on clocks, cpufreq and CPU cooling, syscon regmap, interrupts, nvmem, platform OF matching, thermal-zone registration with trips, and runtime PM.

## Integration Points
Compatible strings `"fsl,imx6q-tempmon"`, `"fsl,imx6sx-tempmon"`, and `"fsl,imx7d-tempmon"` select SoC data. It can bind cpufreq cooling to the passive trip and registers a named `"imx_thermal_zone"`.

## Risks
The static `trips[]` array is modified per device, so multiple instances would share trip state. Calibration and temperature-grade parsing are critical for accurate shutdown margins. Legacy cooling fallback must avoid duplicating DT-declared cooling devices.

## Test/Build Signals
Build with thermal, regmap/syscon, nvmem, runtime PM, and optional cpufreq cooling. Runtime signals include correct calibration logs, passive/critical trip values below max grade, alarm IRQ updates, cpufreq cooling registration when expected, and clean suspend/resume.
