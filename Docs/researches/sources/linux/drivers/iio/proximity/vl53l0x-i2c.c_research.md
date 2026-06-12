# Research: sources/linux/drivers/iio/proximity/vl53l0x-i2c.c

## Purpose
`vl53l0x-i2c.c` supports the ST VL53L0X FlightSense time-of-flight ranging sensor over I2C. It exposes distance measurements through IIO direct reads and, when an IRQ is present, an IIO triggered buffer.

## Important APIs/Data Structures
`struct vl53l0x_data` holds the I2C client, completion, VDD regulator, optional reset GPIO, and optional IIO trigger. `vl53l0x_channels` exposes an `IIO_DISTANCE` channel with raw and scale plus a timestamp. `vl53l0x_info` provides `read_raw` and trigger validation.

## Control Flow
Probe verifies required SMBus functionality, reads and reports the model ID, enables the regulator, deasserts reset, registers a cleanup action, configures IIO metadata, and optionally creates a trigger, configures GPIO interrupts, and sets up a triggered buffer. Direct reads write `VL_REG_SYSRANGE_START` for a single measurement, wait on IRQ completion or poll range status, read the 12-byte result block, and return the big-endian millimeter distance from bytes 10-11. Buffer enable switches to continuous mode; disable returns to single mode, waits for any in-flight reading, and clears IRQ.

## Dependencies
The driver depends on I2C SMBus byte/block transfers, regulator and GPIO descriptor APIs, optional IRQs, IIO triggers, and triggered buffers. It uses unaligned big-endian helpers for result extraction.

## Integration Points
Device matching is via I2C ID `vl53l0x` and OF compatible `st,vl53l0x`. The optional device-owned trigger feeds buffered distance samples on new-sample-ready interrupts. Raw scale reports millimeters as meters using `0.001`.

## Risks
Without IRQ, direct reads poll a fixed 20 attempts and can timeout under slow hardware conditions. With IRQ, direct reads rely on `HZ/10`, while the buffer path assumes continuous mode and IRQ clear ordering. The file notes TODOs for FIFO, range selection, continuous-mode refinement, and stricter sensor-ID checking.

## Test/Build Signals
Build requires IIO buffer/trigger support and I2C SMBus block capability. Runtime validation includes power sequencing, optional reset behavior, model-ID read, direct raw distance reads, scale reporting, IRQ configuration, continuous buffered capture, and clean IRQ clearing after samples.
