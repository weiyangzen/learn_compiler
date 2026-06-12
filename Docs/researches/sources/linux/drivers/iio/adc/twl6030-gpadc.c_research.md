# Research: sources/linux/drivers/iio/adc/twl6030-gpadc.c

## Purpose

This platform IIO driver supports TWL6030 and TWL6032 GPADC blocks. It exposes raw or processed readings for PMIC internal and external analog channels, performs factory trim calibration, starts conversions through variant-specific registers, waits for completion IRQs, and manages GPADC module power and input routing.

## Important APIs/Data Structures

- `struct twl6030_ideal_code` describes two-point ideal calibration data per channel.
- `struct twl6030_chnl_calib` stores computed gain, gain-error, and offset-error correction values.
- `struct twl6030_gpadc_platform_data` selects variant channel tables, ideal data, start-conversion function, result-register mapping, and calibration routine.
- `struct twl6030_gpadc_data` holds device state, mutex, conversion completion, calibration table, and platform data.
- `twl6030_pdata` and `twl6032_pdata` distinguish the two PMIC families.

## Control Flow

Probe obtains match data, allocates IIO state and a calibration table, initializes lock/completion, runs the variant calibration function, requests the GPADC IRQ, unmasks end-of-conversion interrupts, enables the GPADC module, wires USB VBUS/ID and battery/charger measurement inputs, and registers IIO. Reads lock the device, start conversion using the variant callback, wait up to five seconds for the completion signaled by the IRQ handler, then return raw or processed data. Raw reads fetch the result register and apply code correction for calibrated channels. Processed reads multiply corrected code by the per-channel gain and scale back to mV-range values. Suspend and resume reset or set the GPADC module.

## Dependencies

The driver depends on TWL MFD I2C helpers, TWL interrupt mask/unmask helpers, platform devices, OF match data, IIO direct mode, threaded IRQs, completions, mutexes, PM sleep hooks, and fixed-point calibration arithmetic.

## Integration Points

It binds to `ti,twl6030-gpadc` and `ti,twl6032-gpadc`. Userspace sees a variant-specific IIO channel table, with some channels exposing raw and others processed values. Input routing writes touch TWL USB and ID modules plus ID0/ID1 registers.

## Risks

Calibration indexing depends on lookup entries matching channel numbers; channels without calibration data are intentionally raw. TWL6030 and TWL6032 have different result-register semantics, so using the wrong platform data would return wrong channels. The conversion wait timeout is long and interrupt-dependent; missed IRQs block reads for up to five seconds. Remove disables IRQ and unregisters IIO but module/input routing side effects are mostly not unwound beyond suspend/reset paths.

## Test/Build Signals

Build signals include TWL MFD, platform, IRQ, PM, and IIO APIs. Runtime signals include successful calibration-register reads, IRQ completion after conversion start, raw and processed channel reads, correct behavior for both TWL6030 and TWL6032 compatibles, GPADC interrupt masking on remove, and suspend/resume writes toggling the module.

