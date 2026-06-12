# Research: sources/linux/drivers/rtc/rtc-pcf85063.c

## Purpose
This file implements RTC support for PCF85063-family chips and related Micro Crystal RV8063/RV8263 devices. It provides BCD timekeeping, optional alarms, voltage-loss reporting, offset calibration, one-byte battery-backed NVMEM, optional clock output registration, and both I2C and SPI front ends.

## Important APIs/data structures
`struct pcf85063_config` carries the regmap configuration and feature flags such as alarm support and forced 7000 fF load capacitance. `struct pcf85063` stores the RTC device, regmap, and optional common-clock `clk_hw`. `pcf85063_rtc_ops` wires the RTC core to read/set time, offset, alarm, alarm IRQ enable, and ioctl handling. NVMEM access is implemented by `pcf85063_nvmem_read()` and `pcf85063_nvmem_write()`.

## Control flow
Bus-specific probes create a regmap and call shared `pcf85063_probe()`. The shared probe checks presence by reading the seconds register, allocates the RTC, performs a software reset if power loss is detected, applies quartz load capacitance, sets RTC ops and range limits, conditionally requests an IRQ for alarm-capable variants, registers NVMEM, optionally registers CLKOUT, and registers the RTC. Time read bulk-reads all seven time registers to avoid losing a second while the chip blocks updates. Time set stops the divider, writes all time fields, then restarts. Alarm setup clears AIE/AF, writes alarm registers with weekday disabled, and restores enable state.

## Dependencies
The driver depends on regmap, I2C, SPI, RTC, BCD helpers, OF properties, PM wake IRQ helpers, and optional common clock support. It reads `quartz-load-femtofarads` and optional clock output names from firmware nodes. SPI support is specific to RV8063 and uses regmap read/write flag masks.

## Integration points
I2C IDs and OF compatibles bind PCF85063, PCF85063TP, PCF85063A, PCA85073A, and RV8263. SPI IDs and OF compatibles bind RV8063. The RTC core consumes feature bits for alarm resolution and update interrupt absence. The common clock framework can expose `pcf85063-clkout` unless a fixed child clock already exists. NVMEM consumers can access the single RAM byte.

## Risks
The time registers must be read in one transaction to avoid missing updates. Power-loss handling intentionally resets the device because of documented POR corruption risk. Alarm support depends on both chip variant and IRQ availability. Offset calibration must choose between two step modes and enforce hardware range. Clock output frequency zero represents off, so rate selection and prepare/unprepare must preserve the off state correctly.

## Test/build signals
Useful build signals are successful compilation with I2C-only, SPI-only, and common-clock configurations. Runtime signals include probe presence detection, POR warning/reset behavior, valid RTC reads after OS flag clearing, alarm IRQ delivery on variants with IRQs, NVMEM byte access, offset read/write round trips, and CLKOUT registration when enabled.
