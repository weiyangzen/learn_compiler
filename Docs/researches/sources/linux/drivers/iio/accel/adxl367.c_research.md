# Research: sources/linux/drivers/iio/accel/adxl367.c

## Purpose
This is the bus-independent IIO core for the Analog Devices ADXL367 3-axis accelerometer. It exposes direct raw reads, scale and sampling-frequency controls, activity/inactivity events, a hardware FIFO-backed buffer, temperature, and external ADC voltage channels while leaving bus-specific FIFO access to the transport drivers.

## Important APIs/data structures
The main state is `struct adxl367_state`, which holds the `regmap`, transport `ops/context`, mutex, ODR/range state, activity thresholds/timers, FIFO watermark/set size, and DMA-aligned buffers. `adxl367_probe()` is the exported entry point used by I2C and SPI wrappers. IIO integration is through `adxl367_info`, `adxl367_buffer_ops`, `adxl367_channels`, `adxl367_events`, and available scan masks that map selected channels to hardware FIFO formats.

## Control flow
Probe allocates an IIO device, enables `vdd` and `vddio`, writes a software reset, verifies `DEVID`, programs default thresholds, looped activity mode, 400 Hz ODR, timers, and measurement mode, then registers a kfifo buffer, threaded IRQ, and the IIO device. Raw reads claim direct mode, optionally enable temp/ADC blocks, bulk-read a 16-bit big-endian sample, mask/sign-extend 14-bit data, and disable auxiliary conversion again. Configuration changes generally take the chip to standby, update registers, recompute dependent thresholds or timers, and re-enter measurement mode.

## Dependencies
The core depends on Linux IIO, IIO events, kfifo buffers, regmap, regulators, IRQ helpers, unaligned helpers, bitfield helpers, and `adxl367.h`. It depends on the transport callback `ops->read_fifo()` for FIFO draining because the I2C and SPI FIFO paths differ.

## Integration points
Transport modules call `adxl367_probe()` with a configured regmap, IRQ number, context pointer, and FIFO read operation. Userspace integration is through standard IIO raw/scale/offset/sampling-frequency attributes, event attributes for referenced activity thresholds/periods, hwfifo attributes, debugfs register access, and buffered scan masks. The IRQ handler publishes activity events and reads FIFO entries on FIFO-full status.

## Risks
Many writes require standby; missed measurement gating can leave hardware in an inconsistent state. FIFO watermark is expressed in scan sets but hardware stores samples, so `fifo_set_size` must match active scan masks. Changing range rescales cached activity thresholds, which can lose precision. IRQ handling treats FIFO-full as the drain condition, so watermark/status semantics must match the device. Auxiliary temp/ADC channels have enable/settling delays that can affect direct-read latency.

## Test/build signals
Compile signals include namespace export/import compatibility with `IIO_ADXL367`, availability of `FIELD_PREP/FIELD_GET`, and IIO kfifo APIs. Functional signals are successful ID verification, regulator enable, IRQ request, IIO device registration, valid raw/scale/frequency sysfs reads, event enable/readback, buffer enable with supported scan masks, and FIFO data pushed without read errors.
