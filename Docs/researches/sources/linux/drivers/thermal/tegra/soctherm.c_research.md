# Research: sources/linux/drivers/thermal/tegra/soctherm.c

## Purpose
This is the common NVIDIA Tegra SOCTHERM thermal management driver. It initializes calibrated TSENSOR hardware, exposes CPU/GPU/MEM/PLL thermal zones, programs hardware thermtrip and throttle thresholds, registers hardware throttle cooling devices, handles thermal and over-current interrupts, and provides optional debugfs register dumps.

## Important APIs and Data Structures
`struct tegra_soctherm` holds runtime state: MMIO regions, clocks, reset, IRQs, calibration values, thermal zones, SoC descriptor, throttle configs, debugfs entry, and a thermal-control mutex. `struct tegra_thermctl_zone` backs each thermal zone. `struct soctherm_throt_cfg` and `struct soctherm_oc_cfg` describe light/heavy/OC throttle behavior. The thermal-zone ops are `tegra_thermctl_get_temp()`, `tegra_thermctl_set_trip_temp()`, and `tegra_thermctl_set_trips()`.

## Control Flow
`tegra_soctherm_probe()` matches a SoC descriptor, maps SOCTHERM and CAR/CCROC registers, obtains reset and clocks, calculates fuse calibration, enables clocks, parses optional `nvidia,thermtrips`, registers hardware throttle cooling devices, initializes sensors, registers each thermal zone, programs thermtrip/throttle hardware trips, initializes interrupts, and creates debugfs. Runtime zone reads translate SOCTHERM readback format to millicelsius. Trip updates clamp temperatures to hardware range, program level thresholds, and enable interrupt bits. Thermal IRQs disable asserted bits in the top half and update affected thermal zones in the threaded handler. EDP/OC IRQs acknowledge OC alarms, optionally re-enable them, and dispatch nested IRQs through an IRQ domain.

## Dependencies
The driver depends on platform resources named `soctherm-reg`, `car-reg`, or `ccroc-reg`, clocks named `tsensor` and `soctherm`, reset named `soctherm`, Tegra fuse calibration helpers, devicetree thermal zones, DT throttle configuration, thermal cooling-device APIs, IRQ domains, and SoC descriptors from the Tegra114/124/132/210 data files.

## Integration Points
The `tegra_soctherm_of_match` table binds compatibles to `struct tegra_soctherm_soc` data. Registered thermal zones participate in the generic thermal core, and light/heavy throttle cooling devices are registered with `thermal_of_cooling_device_register()` so DT thermal maps can bind them to hot trips. Hardware thermtrip provides emergency shutdown independent of the thermal governor. Debugfs exposes `soctherm/reg_contents` when `CONFIG_DEBUG_FS` is enabled.

## Risks
The hardware programming paths assume descriptor masks, thresholds, and sensor IDs match DT bindings. Missing IRQ resources are treated as debug-only nonfatal paths, which may leave the system polling-only or without OC reporting. `tegra_soctherm_set_hwtrips()` uses the thermtrip temperature when programming a throttle hot trip, so changes around hot-trip selection need careful review. Probe error paths disable clocks only after clocks are enabled; devm resources handle most other cleanup.

## Test and Build Signals
Build signals include successful composite builds for each enabled `CONFIG_ARCH_TEGRA_*_SOC`. Runtime signals include probe messages for thermtrip/throttrip programming, valid temperatures in four thermal zones, thermal interrupts when thresholds are crossed, visible throttle cooling devices for configured DT nodes, correct suspend/resume reprogramming, and readable `debugfs/soctherm/reg_contents` on debugfs builds.
