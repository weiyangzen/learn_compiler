# Research: sources/linux/drivers/iio/adc/rohm-bd79124.c

## Purpose

This file implements an I2C IIO ADC driver for the ROHM BD79124 ADC/GPO device. It exposes voltage ADC channels, optional threshold events when an IRQ is present, and a GPIO chip for pins not reserved by ADC channel firmware description.

## Important APIs and Data Structures

- `struct bd79124_data` stores the regmap, supply-derived full-scale voltage, event threshold caches, alarm suppression state, delayed work, mutex, and embedded `gpio_chip`.
- `bd79124_regmap` defines 16-bit register addressing, 8-bit values, read/write command flags, maple cache, volatile status/result ranges, and precious event flag registers.
- `bd79124_chan_template` and `bd79124_chan_template_noirq` select whether IIO channels include event specs.
- `bd79124_read_reg_to_int()` and `bd79124_write_int_to_reg()` convert the chip's split 12-bit register format.
- GPIO callbacks implement output-only GPO lines through `BD79124_REG_GPO_VAL` and `BD79124_REG_PINCFG`.

## Control Flow

Probe initializes regmap, enables `vdd` and `iovdd`, creates delayed work, chooses the event-capable or no-IRQ channel template, allocates ADC channels from firmware, initializes hardware, optionally requests a threaded IRQ, registers the IIO device, then configures remaining pins as GPOs. Direct raw reads force the sequencer into auto mode, temporarily replace the auto channel mask with the requested channel, delay for conversion, read the recent result register, and restore the previous channel mask. Event enabling starts background measurement, selects the channel for alerts, restores cached thresholds, and enables the comparator. IRQ top half records a timestamp; threaded handling reads high/low event flags, pushes IIO threshold events, suppresses the triggering threshold for one second, acknowledges flags, and later restores thresholds from delayed work.

## Dependencies

The driver depends on I2C, regmap, regulator consumers, IIO ADC helpers, IIO events, threaded IRQs, delayed work, and gpiolib. Firmware channel allocation comes from `devm_iio_adc_device_alloc_chaninfo_se()`. The GPIO side depends on the same register map and on pin mux state derived from the IIO channel list.

## Integration Points

Device matching uses `rohm,bd79124` and the `bd79124` I2C ID. IIO exposes raw and scale attributes; IRQ-backed devices expose rising/falling threshold enable/value and shared hysteresis event controls. GPIO registration only covers pins not listed as ADC channels. Supplies are named `vdd` and `iovdd`.

## Risks

The ADC and GPIO functions share pin configuration, so firmware channel descriptions directly affect exported GPIO lines. Threshold disable is emulated by writing min/max limits because the hardware cannot independently mask rising and falling directions. The event rate limiter depends on cached thresholds and delayed work; failures can leave alarms suppressed or restored late. Raw reads temporarily disturb the background sequencer, so restoration failures can affect event monitoring. `bd79124_enable_event()` appears to use `alarm_f_limit` for both directions when selecting the cached limit, which is worth reviewing against intended rising-threshold behavior.

## Test and Build Signals

Build coverage needs I2C, REGMAP, IIO, IIO events, GPIO, and regulator support. Runtime checks should cover operation with and without IRQ, direct raw reads while events are enabled, threshold value/enable/hysteresis sysfs paths, one-second event suppression and re-enable, GPIO export for unused pins, invalid channel rejection, and regulator/regmap failure paths.
