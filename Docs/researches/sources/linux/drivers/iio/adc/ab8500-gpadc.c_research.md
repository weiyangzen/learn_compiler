# Research: sources/linux/drivers/iio/adc/ab8500-gpadc.c

## Purpose

This file implements the ST-Ericsson AB8500/AB8540 general-purpose ADC IIO driver. It arbitrates GPADC conversions for internal rails, battery and charger measurements, accessory detection, die or crystal temperature, and combined battery-current measurement paths.

## Important APIs/Data Structures

- `enum ab8500_gpadc_channel` defines hardware channel IDs, including combined voltage/current conversions and the virtual IBAT channel.
- `struct ab8500_adc_cal_data` stores gain, offset, and OTP calibration endpoints for calibrated channel classes.
- `struct ab8500_gpadc_chan_info` stores firmware-defined channel configuration: name, ID, hardware-trigger mode, edge, averaging, and trigger timer.
- `struct ab8500_gpadc` stores device state, parent AB8500 pointer, parsed channels, completion, regulator, IRQs, and calibration data.
- `ab8500_gpadc_read()` is the core conversion routine; it checks busy state, programs channel/averaging/control registers, waits for conversion completion IRQ, reads result registers, handles optional second IBAT result, and disables the ADC.
- `ab8500_gpadc_ad_to_voltage()` converts raw ADC codes to millivolts, milliamps, or temperature-like processed values using calibration when available.

## Control Flow

- Probe allocates the IIO device, gets the parent AB8500 state, parses child firmware nodes into channel specs and internal channel info, obtains software and optional hardware conversion IRQs, initializes the completion, requests IRQ handlers, enables the `vddadc` regulator, enables runtime PM, reads OTP calibration, and registers the IIO device.
- A userspace or consumer read resolves the channel config, performs a conversion through `ab8500_gpadc_read()`, then returns raw or processed values.
- Software conversions program `CTRL2`, start conversion through `CTRL1`, and read mandatory data registers; hardware conversions program `CTRL3`, enable trigger handling, and read auto data registers.
- The shared IRQ handler completes `gpadc->complete`, releasing the waiting conversion path.
- Runtime PM suspend/resume disables/enables the `vddadc` regulator.

## Dependencies

- ABx500 MFD register access helpers, AB8500 variant helpers, platform devices, threaded IRQs, completions, runtime PM, regulators, delay APIs, and random-device entropy.
- IIO core, fwnode channel translation, and sysfs-facing raw/processed read semantics.
- Firmware child nodes describing available ADC channels through `reg` properties.

## Integration Points

- The driver is registered with `builtin_platform_driver()` under name `ab8500-gpadc`, matching the Kconfig bool build model.
- Other devices can reference IIO channels through firmware; `ab8500_gpadc_fwnode_xlate()` maps fwnode args to IIO channel indexes.
- AB8500/AB8540 variant detection changes available IRQs, OTP calibration layout, and IBAT calibration support.
- Regulator runtime PM gates the VTVout/VDDADC supply around conversions.

## Risks

- Conversion sequencing is sensitive: failing to disable the ADC on errors can leave the busy bit stuck for later conversions.
- Calibration parsing involves packed OTP bitfields and division by endpoint differences; corrupt OTP values can disable calibration or risk bad processed values.
- Hardware-trigger conversion is only supported when a hardware conversion IRQ exists; double conversion with IBAT is only supported in software mode.
- Firmware must define channel children; no default channel list is created.
- Runtime PM error handling uses both autosuspend and immediate put paths, so regulator state must be checked carefully when changing probe or read paths.

## Test/Build Signals

- Build signal: `CONFIG_AB8500_GPADC` is a bool depending on AB8500 core and regulator support, and the Makefile builds `ab8500-gpadc.o`.
- Probe signal: channel parsing, IRQ requests, regulator enable, calibration read, runtime PM setup, and IIO registration succeed.
- Runtime signal: raw reads complete before timeout and processed reads return calibrated or interpolated values without `GPADC busy` or timeout logs.
- Firmware signal: fwnode channel references resolve through `ab8500_gpadc_fwnode_xlate()`.
