# Research: sources/linux/drivers/thermal/uniphier_thermal.c

## Purpose
This platform driver exposes Socionext UniPhier PVT thermal monitoring through the thermal framework. It initializes calibration, configures periodic temperature monitoring, programs alert thresholds from thermal trips, and handles alert interrupts.

## Important APIs/Data Structures
Key structures are `struct uniphier_tm_soc_data`, holding SoC-specific base offsets, and `struct uniphier_tm_dev`, holding regmap, device, alert state, thermal zone, and SoC data. Important functions are `uniphier_tm_initialize_sensor()`, `uniphier_tm_get_temp()`, `uniphier_tm_probe()`, IRQ handlers, and enable/disable helpers.

## Control Flow
Probe allocates state, gets IRQ and parent syscon regmap, initializes the sensor, requests a threaded IRQ, registers a DT thermal zone, walks trips to program alert channels, validates that a critical trip is at or below 120 C, and starts monitoring. The hard IRQ disables the line and clears alert state, then wakes the thread; the thread updates the thermal zone. Removal disables interrupts and stops PVT monitoring.

## Dependencies
It depends on platform/OF matching, syscon/regmap, threaded IRQs, and `devm_thermal_of_zone_register()`.

## Integration Points
Compatible strings select PXS2 or LD20-style register layout. Device-tree trips become hardware alert thresholds through `thermal_zone_for_each_trip()`.

## Risks
There are only three alert channels; the trip walk increments without checking `ALERT_CH_NUM`, so more than three trips can overrun `alert_en` and program beyond intended channels. The hard IRQ disables the IRQ but no local code re-enables it, so behavior depends on threaded IRQ core semantics or external handling.

## Test/Build Signals
Runtime signals include successful syscon regmap lookup, thermal-zone registration, valid calibration fallback from `socionext,tmod-calibration`, readable temperatures, and interrupt-driven thermal updates.
