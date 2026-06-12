# Research: sources/linux/drivers/thermal/mediatek/lvts_thermal.c

## Purpose
`lvts_thermal.c` implements MediaTek Low Voltage Thermal Sensor support for multiple SoC domains and controller layouts. It reads efuse calibration streams, initializes LVTS controllers through command sequences, converts raw measurements to temperatures, handles threshold interrupts, supports suspend/resume, and optionally exposes debugfs register dumps.

## Important APIs and Data Structures
`struct lvts_data` is the platform descriptor with controller arrays, command sequences, conversion coefficients, calibration layout, and platform ops. `struct lvts_ctrl_data` describes one controller's sensors, valid sensor mask, offset, and measurement mode. `struct lvts_domain` owns the mapped domain, clock, reset, calibration buffer, and controller array. `struct lvts_ctrl` stores per-controller base, thresholds, calibration values, and sensors. `struct lvts_sensor` is thermal-zone private data. Key APIs are `lvts_get_temp()`, `lvts_set_trips()`, `lvts_irq_handler()`, `lvts_domain_init()`, and `lvts_probe()`.

## Control Flow
Probe gets match data, enables the domain clock, maps MMIO, obtains reset and IRQ, reads and concatenates NVMEM calibration cells, initializes golden temperature, allocates controllers, decodes per-sensor calibration bytes, resets the domain, then for each controller enables LVTS clocking, connects with configuration commands, initializes, writes calibration registers, configures sampling/interrupt registers, and starts sensors that have thermal-zone DT entries. Interrupts scan every controller, map status bits back to sensors, update the corresponding thermal zones, and clear W1C status. Suspend disables monitoring and clocks; resume re-enables them.

## Dependencies
The driver depends on platform resources, clocks, reset controls, thermal OF, NVMEM cells, regmap-style MMIO helpers, debugfs when enabled, and MediaTek SoC binding constants for thermal sensor IDs.

## Integration Points
Device tree compatibles select SoC-specific LVTS domain data such as `mediatek,mt8195-lvts-mcu` or `mediatek,mt7988-lvts-ap`. Thermal zone IDs come from each `lvts_sensor.dt_id`. NVMEM cells listed in `nvmem-cell-names` are concatenated into the calibration stream. Thermal trip programming calls `.set_trips`, which updates hardware low/high thresholds and interrupt masks.

## Risks
Calibration byte offsets are highly SoC-specific and some layouts are intentionally non-linear; wrong offsets produce incorrect temperatures. Global `golden_temp` and `golden_temp_offset` are shared across instances. Some platform data must provide conversion ops; missing ops would break raw conversion. `lvts_get_temp()` returns `-EAGAIN` until the valid bit appears, so early reads can fail. Interrupt masking is controller-wide and only one effective high/low threshold pair is programmed per controller, so per-sensor threshold interactions need care.

## Test and Build Signals
Build coverage comes from `CONFIG_MTK_LVTS_THERMAL`, with optional `CONFIG_MTK_LVTS_THERMAL_DEBUGFS`. Runtime success includes probe messages for golden temperature, initialized thermal zones for described sensors, valid measurement registers, working trip interrupts, and resume restoring monitoring. Failure signals include missing clock/reset/IRQ, failed NVMEM cell reads, invalid calibration with no default, controller connection failure, and `Failed to initialize the lvts domain`.
