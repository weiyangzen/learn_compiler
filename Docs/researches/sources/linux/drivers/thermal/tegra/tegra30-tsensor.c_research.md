# Research: sources/linux/drivers/thermal/tegra/tegra30-tsensor.c

## Purpose
This file implements the Tegra30 TSENSOR platform driver. It directly programs the two-channel Tegra30 thermal sensor block, derives temperature conversion coefficients from fuses, registers thermal zones, programs hot and emergency-reset thresholds, and handles TSENSOR interrupts.

## Important APIs and Data Structures
`struct tegra_tsensor` is the driver state containing MMIO base, clock, reset, device, channel swap flag, two channels, and calibration coefficients. `struct tegra_tsensor_channel` stores per-channel MMIO base, ID, parent pointer, and thermal-zone device. `struct tegra_tsensor_calibration_data` holds the quadratic conversion coefficients. Thermal-zone ops are `tegra_tsensor_get_temp()` and `tegra_tsensor_set_trips()`.

## Control Flow
Probe allocates state, maps registers, obtains the IRQ, clock, and reset, reads fuse calibration, enables hardware, registers both channels as thermal zones if present in DT, programs each hardware channel's hot and critical thresholds, enables channels, and requests the threaded IRQ. Temperature reads poll for a valid current counter, reject overflow, and convert the counter through linear-plus-quadratic calibration. Suspend disables zones/channels and clocks; resume re-enables hardware and channels.

## Dependencies
The driver depends on Tegra fuse reads and SKU revision data, reset and clock frameworks, MMIO polling helpers, thermal OF zone registration, hwmon helper integration, platform IRQs, and DT compatible `nvidia,tegra30-tsensor`.

## Integration Points
Thermal zones are registered by channel index. The thermal core calls `.set_trips`, which programs the high threshold into TSENSOR level 1. The driver programs level 2 as hot and level 3 as PMC emergency shutdown based on DT trips or defaults. IRQ handling acknowledges channel status and updates the thermal zone.

## Risks
Unsupported ATE versions fail probe, so older or unusual silicon may lack thermal management. Channel remapping for older ATE versions is fuse-version dependent. The emergency reset threshold is intentionally set 5 C above the critical trip and clamped to 90 C, so DT trip changes must account for hardware limits. The code avoids a race by enabling channels before requesting the IRQ; edits around this order need care.

## Test and Build Signals
Build requires `CONFIG_TEGRA30_TSENSOR`. Runtime signals include fuse calibration log messages, two possible `tegra30-tsensor` thermal zones, hwmon sysfs for registered channels, successful interrupt handling on threshold crossings, and suspend/resume preserving channel operation.
