# Research: sources/linux/drivers/iio/adc/twl4030-madc.c

## Purpose

This platform IIO driver supports the TWL4030 MADC module for battery, charger, USB, and general analog measurements. It exposes raw, averaged raw, and processed IIO readings while handling TWL I2C register access, software conversion requests, PMIC-specific scaling, current/temperature conversions, bias current setup, and MADC power/clock configuration.

## Important APIs/Data Structures

- `struct twl4030_madc_request` describes a conversion request with channel bitmap, averaging, method, wait/IRQ type, raw-vs-processed mode, state flags, and result buffer.
- `struct twl4030_madc_data` holds device state, mutex, USB bias regulator, per-method request slots, IRQ-register selection, and ISR/IMR addresses.
- `twl4030_conversion_methods` maps RT/SW1/SW2 methods to select, average, result-base, and control registers.
- `twl4030_madc_iio_channels` defines 16 voltage/temp/current channels.
- `twl4030_divider_ratios` and `twl4030_therm_tbl` implement processed conversion math.

## Control Flow

Probe validates platform data or firmware, allocates the IIO device, chooses primary or secondary MADC IRQ registers, powers on MADC, enables the battery-type current generator, enables battery measurement, ensures the MADC high-frequency clock is enabled, requests a threaded IRQ, stores the global `twl4030_madc`, routes selected USB analog inputs to MADC, enables the `vusb3v1` regulator, and registers IIO. IIO reads build a wait-mode SW1 or SW2 request, choose raw/processed/averaged behavior from the mask, and call `twl4030_madc_conversion()`. Conversion writes selected channels and optional averaging masks, starts SW conversion, waits for EOC, reads result registers, and optionally converts raw ADC codes to mV, battery current, or battery temperature.

## Dependencies

The driver depends on TWL MFD I2C helpers, platform devices, IIO direct mode, regulators, threaded IRQs, mutexes, jiffies/timeouts, and optional platform data or firmware property `ti,system-uses-second-madc-irq`.

## Integration Points

It binds to OF compatible `ti,twl4030-madc` and platform alias `twl4030_madc`. Other kernel code historically could use the internal request/conversion pattern, but in this file IIO is the visible integration. USB and charger TWL modules are configured as part of probe for selected channels.

## Risks

The global `twl4030_madc` pointer means only one active instance is represented by conversion calls. The IRQ handler supports pending request slots, but IIO reads use polling/wait conversion, so paths must remain consistent. Processed temperature and current conversions depend on PMIC charger registers and lookup tables. Error cleanup must turn off current generator, MADC power, and `vusb3v1` in the right order.

## Test/Build Signals

Build signals include TWL MFD, regulator, platform, IRQ, and IIO APIs. Runtime signals include successful MADC power and clock enable, registered 16 IIO channels, raw/average/processed reads, SW1/SW2 conversion timeout handling, correct USB input routing, and cleanup disabling bias/current and regulator on remove or probe failure.

