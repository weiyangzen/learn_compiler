# Research: sources/linux/drivers/thermal/sun8i_thermal.c

## Purpose
This file implements the Allwinner sun8i/sun50i THS thermal sensor platform driver. It maps THS MMIO registers, enables clocks and resets, loads optional SID/NVMEM calibration data, registers one thermal zone per hardware sensor through devicetree, and drives zone updates from THS data-ready interrupts.

## Important APIs and Data Structures
`struct ths_device` is the runtime device state: regmap, clocks, reset, optional SRAM regmap field, chip descriptor, and up to four `struct tsensor` entries. `struct ths_thermal_chip` is the per-SoC descriptor with sensor count, linear conversion constants, calibration/init/IRQ callbacks, register layout, and clock/SRAM requirements. The thermal-zone API surface is `ths_ops.get_temp`, implemented by `sun8i_ths_get_temp()`.

## Control Flow
`sun8i_ths_probe()` allocates `ths_device`, selects the matched chip descriptor, initializes resources, gets the IRQ, programs the hardware, registers thermal zones, and only then requests the threaded IRQ to avoid updates before zones exist. Resource setup maps registers, creates a regmap, deasserts reset, enables bus/mod clocks when needed, sets the module clock to 24 MHz, obtains the H616 SRAM regmap field when required, and applies calibration. Runtime temperature reads fetch the sensor data register, reject zero data with `-EAGAIN`, convert the raw value through the chip formula, and apply any factory-test deviation.

## Dependencies
The driver depends on platform devices and OF matching, regmap MMIO access, reset and clock frameworks, NVMEM cells named `calibration`, optional Allwinner SRAM regmap phandles, threaded IRQs, thermal OF zone registration, and `thermal_hwmon` sysfs helpers.

## Integration Points
The `of_ths_match` table maps Allwinner compatible strings to chip descriptors for A83T, H3, R40, A64, A100, H5, H6, D1, and H616 families. Registered thermal zones are indexed by sensor ID and are updated from `sun8i_irq_thread()` when per-sensor data interrupts are acknowledged. Successful zones also get hwmon exposure through `devm_thermal_add_hwmon_sysfs()`.

## Risks
Calibration is optional except for probe deferral, so boards without readable NVMEM may boot with less accurate temperatures. `clk_set_rate(tmdev->mod_clk, 24000000)` is called even on descriptors without `has_mod_clk`, so this relies on common clock helpers tolerating the pointer state in those configurations. Per-zone registration failures other than `-EPROBE_DEFER` are ignored, which can hide bad DT wiring while allowing other sensors to work. H6-style calibration silently skips sensors whose computed value exceeds 12 bits.

## Test and Build Signals
Build coverage comes from enabling the Allwinner thermal driver and the thermal, regmap, clock, reset, NVMEM, and OF infrastructure. Runtime signals include successful probe on each compatible, nonzero temperature reads, hwmon attributes for registered zones, IRQ-driven thermal updates, correct probe deferral when SID/SRAM providers are late, and warning-only behavior for missing or out-of-range calibration.
