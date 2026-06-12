# Research: sources/linux/drivers/thermal/imx8mm_thermal.c

## Purpose
This driver supports the NXP i.MX8MM/i.MX8MP Thermal Monitor Unit. It registers one or two thermal zones depending on SoC generation and loads OCOTP calibration into TMU registers.

## Important APIs/Data Structures
`struct thermal_soc_data` describes sensor count, TMU version, and get-temp callback. `struct imx8mm_tmu` owns base registers, clock, SoC data, and a flexible array of `struct tmu_sensor`. Calibration helpers program `TASR`, `TRIM`, and `TCALIV` registers from nvmem.

## Control Flow
Probe allocates space for all sensors, maps MMIO, enables the clock, disables the TMU, registers each sensor with `devm_thermal_of_zone_register()`, loads version-specific calibration from `nvmem-cells` when present, selects all probes for TMU v2, and enables the monitor. Temperature callbacks read `TRITSR`, validate readiness/range, and return millicelsius.

## Dependencies
It depends on clocks, MMIO, OF match data, nvmem consumers, bitfield helpers, thermal-of registration, and local hwmon integration.

## Integration Points
Compatible strings `"fsl,imx8mm-tmu"` and `"fsl,imx8mp-tmu"` choose one-sensor TMU v1 or two-sensor TMU v2 behavior. DT thermal-zone indexes must align with sensor indexes, and OCOTP nvmem cells provide calibration.

## Risks
Missing calibration is tolerated for old DTs but may produce inaccurate temperatures. V1 ignores a validity bit due to errata and relies on range checks. V2 negative value handling and readiness bits are easy areas for regressions.

## Test/Build Signals
Build with nvmem, clock, OF, and thermal support. Runtime signals include clock enable success, registered zones for all expected sensors, no calibration length errors for v2 cells, and no persistent `-EAGAIN` readings.
