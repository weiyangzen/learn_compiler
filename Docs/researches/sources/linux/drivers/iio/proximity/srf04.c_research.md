# Research: sources/linux/drivers/iio/proximity/srf04.c

## Purpose
This file implements a platform IIO distance driver for SRF04-style ultrasonic sensors using separate trigger and echo GPIOs. It supports Devantech SRF04 and MaxBotix MB1000-family GPIO sensors, optional power GPIO runtime PM, and direct raw distance reads.

## Important APIs/Data Structures
`struct srf04_cfg` stores the trigger pulse width. `struct srf04_data` stores trigger, echo, optional power GPIOs, mutex, IRQ number, rising/falling timestamps, completions, startup time, and matched configuration. The IIO channel is `IIO_DISTANCE` with raw and scale.

## Control Flow
Probe allocates the IIO device, requests `trig`, `echo`, and optional `power` GPIOs, reads optional `startup-time-ms`, rejects sleeping echo GPIOs, maps echo GPIO to an IRQ, requests both-edge IRQs, registers the IIO device, and enables runtime PM if power control exists. Reads optionally resume power, emit the trigger pulse, autosuspend power, wait for rising and falling echo completions, compute pulse duration, reject out-of-range echoes, and convert nanoseconds to millimeters.

## Dependencies
The driver depends on platform/OF matching, GPIO descriptors, IRQs, completions, `ktime`, delays, IIO direct mode, and runtime PM when a power GPIO is present. It uses `iio_device_register()` with explicit remove cleanup rather than fully devm-managed registration.

## Integration Points
OF compatibles include `devantech,srf04` and MaxBotix `mb1000` through `mb1040`; GPIOs are named `trig`, `echo`, and optional `power`. IIO scale is 0.001 m per LSB. Runtime PM drives the power GPIO and sleeps for `startup-time-ms` on resume.

## Risks
Power is autosuspended immediately after the trigger pulse while the echo is still being measured, so hardware must be able to complete echo output after trigger or tolerate the timing. Distance conversion assumes 20 C speed of sound and rejects durations beyond the supported range. Error paths must release the mutex before returning; IRQ resources are devm-managed and always active after probe.

## Test/Build Signals
Build requires GPIO, IRQ, runtime PM, platform, and IIO support. Tests should validate both SRF04 and MaxBotix pulse widths, optional power GPIO behavior, startup-time property, timeout paths for missing echo edges, out-of-range rejection, and remove-time runtime PM disable.
