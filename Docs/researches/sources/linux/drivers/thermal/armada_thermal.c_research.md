# Research: sources/linux/drivers/thermal/armada_thermal.c

## Purpose
This driver exposes Marvell EBU Armada thermal sensors to the Linux thermal framework. It supports legacy single-zone registration for older device trees and multi-sensor thermal-of registration for syscon-backed Armada XP/370/375/380, AP806/AP807, and CP110 variants.

## Important APIs/Data Structures
`struct armada_thermal_data` describes per-SoC register offsets, formula coefficients, validity masks, initialization callbacks, channel selection, and overheat interrupt registers. `struct armada_thermal_priv` owns the `regmap`, selected data table, overheat sensor, and interrupt source; `struct armada_drvdata` stores either a legacy `thermal_zone_device` or per-sensor state. Thermal callbacks are `armada_get_temp_legacy()` and `armada_get_temp()`.

## Control Flow
Probe allocates private data, chooses syscon or MMIO regmap setup, runs SoC initialization, and either registers one tripless zone or loops through child sensors with `devm_thermal_of_zone_register()`. Reads select the requested channel, wait for validity, convert raw codes to millicelsius, then restore the interrupt source channel. Optional threaded IRQ handling disables the line, forces thermal-zone updates on overheat entry/exit, clears DFX cause by reading it, and re-enables the IRQ.

## Dependencies
The file depends on platform devices, OF matching, thermal core, `regmap`, `mfd/syscon`, MMIO, polling helpers, and interrupts. Device-tree compatible strings bind the relevant SoC data.

## Integration Points
It integrates with thermal-of zones, thermal critical trips, platform IRQ resources, parent syscon nodes, and module platform-driver registration.

## Risks
Channel selection is shared with overheat interrupt routing, so reads must restore the interrupt source. Incorrect coefficients or masks can silently report wrong temperatures. Legacy DT compatibility constrains refactoring. Optional interrupt setup must tolerate missing IRQs.

## Test/Build Signals
Build coverage should include `CONFIG_THERMAL_OF`, `CONFIG_REGMAP`, `CONFIG_MFD_SYSCON`, and OF-enabled platform builds. Runtime signals are successful zone registration, valid temperature readings, no `-EIO` from validity polling, and overheat IRQ-driven `thermal_zone_device_update()` activity.
