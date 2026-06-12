# Research: sources/linux/drivers/thermal/qoriq_thermal.c

## Purpose
Implements the Freescale/NXP QorIQ and i.MX8MQ Thermal Monitoring Unit driver. It configures TMU calibration/range registers from device tree, registers up to sixteen thermal zones, reads immediate temperature site registers, and handles clock and monitor enable state across suspend/resume.

## Important APIs/data structures
- `struct qoriq_sensor` stores the thermal site ID passed as thermal-zone private data.
- `struct qoriq_tmu_data` stores TMU revision, range calibration values, regmap, optional clock, and per-site sensor objects.
- Thermal op `tmu_get_temp()` converts TMU Rev1 Celsius or Rev2 Kelvin readings to milli-Celsius.
- Setup helpers: `qoriq_tmu_init_device()`, `qoriq_tmu_calibration()`, and `qoriq_tmu_register_tmu_zone()`.
- Regmap access tables restrict writable/readable register ranges.
- PM callbacks: `qoriq_tmu_suspend()` and `qoriq_tmu_resume()`.

## Control flow
- `qoriq_tmu_probe()` allocates driver data, maps MMIO through regmap with endian selected by the `little-endian` DT property, enables an optional clock, installs a devm cleanup action that disables monitoring, reads the IP block revision, initializes TMU registers, applies calibration from `fsl,tmu-range` and `fsl,tmu-calibration`, registers thermal zones, and stores driver data.
- Zone registration iterates over `SITES_MAX`, attempts `devm_thermal_of_zone_register()` for each site ID, skips absent OF zones, adds hwmon sysfs for registered zones, and then enables only the active site bits.
- Temperature reads first check monitor enable, poll the site's immediate temperature register until the valid bit is set, then decode Rev1 or Rev2 format.
- Suspend disables monitoring and, for Rev2+, sets the command bit before disabling the clock. Resume re-enables the clock, clears the Rev2 command bit, and sets monitor enable again.

## Dependencies
- Linux thermal OF registration, hwmon thermal helper, regmap MMIO, optional clock framework, OF properties, and PM sleep helpers.
- Device tree must provide valid TMU range and calibration arrays.
- Supports `fsl,qoriq-tmu` and `fsl,imx8mq-tmu` compatibles.

## Integration points
- Produces thermal zones for DT-declared TMU sites.
- Adds hwmon sysfs entries through `devm_thermal_add_hwmon_sysfs()`.
- Uses regmap endianness to integrate with big-endian QorIQ style and optional little-endian SoC variants.
- The hardware over-temperature interrupt path is not used; the driver disables TMU interrupts and relies on thermal framework polling/zone policy.

## Risks
- Probe depends on valid `fsl,tmu-range` and `fsl,tmu-calibration`; missing or malformed calibration aborts the driver.
- Rev1 and Rev2 encode temperature differently, including Rev2 half-Kelvin handling via `TRITSR_TP5`.
- Zone registration only enables hardware sites that have OF thermal zones, so DT omissions can leave sensors unmonitored.
- Interrupts are disabled by design, so responsiveness depends on thermal-zone polling/trip setup.

## Test/build signals
- Build requires `CONFIG_THERMAL_OF` style thermal APIs, regmap, OF, and clock support.
- Probe logs failures for memory mapping, regmap initialization, IP version read, calibration data, and sensor registration.
- Runtime signals include registered thermal zones/hwmon attributes, valid non-`-ENODATA` temperature reads, and successful suspend/resume with `REGS_TMR` monitor enable restored.
