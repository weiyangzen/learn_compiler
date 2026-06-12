# Research: sources/linux/drivers/iio/adc/da9150-gpadc.c

## Purpose

This file implements the Dialog DA9150 GPADC IIO driver. It exposes GPIO, bus, system, battery, thermistor, and junction-temperature ADC channels through direct-mode IIO reads, with processed values, scale, and offset where known. It also registers default IIO maps used by the DA9150 charger driver.

## Important APIs/Data Structures

`struct da9150_gpadc` stores the parent DA9150 MFD pointer, device, access mutex, and conversion completion. Hardware channels are enumerated separately from logical IIO channels so the driver can map each exposed channel to a DA9150 mux value.

The channel table uses macros `DA9150_GPADC_CHANNEL_RAW`, `DA9150_GPADC_CHANNEL_SCALED`, and `DA9150_GPADC_CHANNEL_PROCESSED`. `da9150_gpadc_default_maps` maps IBUS, VBUS, TJUNC, and VBAT channels to `da9150-charger`.

## Control Flow

Probe allocates the IIO device, gets the parent DA9150 state, initializes mutex and completion, requests the named `GPADC` threaded IRQ, registers IIO maps, fills IIO metadata, and registers the device.

`da9150_gpadc_read_adc` serializes hardware access, writes `DA9150_GPADC_MAN` with enable and mux bits, drains stale completions, waits up to 5 ms for IRQ completion, bulk-reads two result bytes, unlocks, checks the run bit for timeout, and composes the 10-bit ADC result.

`da9150_gpadc_read_raw` validates logical channel number and dispatches to raw/processed, scale, or offset paths. Processed reads convert GPIO 6 V channels to mV, IBUS to mA, VBUS 21 V to mV, and VSYS 6 V to mV; other channels return raw values. Scaled channels expose formulas for VBAT and junction temperature through IIO scale/offset.

## Dependencies

The driver depends on the DA9150 MFD core and register definitions, platform device creation, named IRQs, completion handling, mutexes, IIO core, and IIO machine maps.

## Integration Points

The main integration point is the DA9150 charger, which consumes mapped IBUS, VBUS, TJUNC, and VBAT channels. Userspace also sees all GPADC channels directly through IIO. The driver relies on the parent MFD register access helpers `da9150_reg_write` and `da9150_bulk_read`.

## Risks

The conversion timeout is only detected after reading result/status; if IRQ delivery is delayed or absent, the run bit check is the final guard. The IRQ handler simply completes the current conversion and does not inspect hardware status, so spurious GPADC IRQs could satisfy a wait. Channel scaling formulas are hardcoded and must match hardware revision assumptions.

The same helper is used for `IIO_CHAN_INFO_RAW` and `IIO_CHAN_INFO_PROCESSED` in `read_raw`; the channel's advertised info mask determines what userspace should request.

## Test/Build Signals

Build coverage requires DA9150 MFD and IIO. Runtime checks should verify that each channel can trigger an IRQ-backed conversion, timeout logging appears when the run bit remains set, default maps register for the charger, and scale/offset attributes appear only on channels with the corresponding info masks.
