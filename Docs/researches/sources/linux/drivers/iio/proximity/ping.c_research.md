# Research: sources/linux/drivers/iio/proximity/ping.c

## Purpose
This file implements a platform IIO distance driver for Parallax PING and LaserPING sensors using a single bidirectional GPIO. It emits a short trigger pulse, switches the GPIO to input, measures echo pulse width with rising/falling IRQs, and converts round-trip time to millimeters.

## Important APIs/Data Structures
`struct ping_cfg` defines trigger pulse length, LaserPING error-code support, and timeout. `struct ping_data` stores the GPIO, mutex, IRQ number, rising/falling timestamps, completions, and selected configuration. Two configurations support `parallax,ping` and `parallax,laserping`. The IIO channel is `IIO_DISTANCE` with raw and scale information.

## Control Flow
Probe allocates the IIO device, selects match data, requests the `ping` GPIO as output-low, rejects sleeping GPIOs, and registers the direct-mode IIO device. Each read locks the device, resets completions, drives the trigger pulse, changes the GPIO to input, dynamically maps and requests both-edge IRQs, waits for rising then falling completion, frees the IRQ, restores output-low direction, checks timeout/error-code ranges, and converts elapsed nanoseconds to distance.

## Dependencies
The driver depends on platform/OF matching, GPIO descriptor APIs, non-sleeping GPIOs, dynamic IRQ request/free, completions, `ktime`, udelay, and IIO direct read APIs. It has no buffer or trigger support.

## Integration Points
Compatible strings are `parallax,ping` and `parallax,laserping`; the GPIO is named `ping`. IIO userspace reads raw distance in millimeters with a scale of 0.001 m per LSB. LaserPING-specific pulse-width ranges are translated to `-EIO` with debug messages.

## Risks
The IRQ is requested and freed on every read, which makes error paths and GPIO direction restoration important. The driver rejects cansleep GPIOs because IRQ handler reads the GPIO directly. Temperature is assumed to be 20 C for speed-of-sound conversion, so distance accuracy shifts with ambient conditions. Long or error-coded pulse widths are reported as I/O errors rather than data.

## Test/Build Signals
Build needs platform device, GPIO, IRQ, and IIO core support. Tests should cover GPIO direction transitions, IRQ request/free error handling, timeout paths for missing edges, LaserPING error windows, scale reporting, and concurrent reads serialized by the mutex.
