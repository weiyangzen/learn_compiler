# Research: sources/linux/drivers/iio/pressure/dlhl60d.c

## Purpose
This file implements an I2C IIO driver for All Sensors DLH low-voltage digital pressure sensors, specifically DLHL60D and DLHL60G variants. It supports direct reads and triggered buffered capture of 24-bit pressure and temperature values.

## Important APIs/Data Structures
- `struct dlh_info` stores chip name, digital offset factor, and full-scale span.
- `struct dlh_state` stores I2C client, variant info, IRQ/completion state, and a 7-byte RX buffer.
- `dlh_channels` defines pressure and temperature scan channels with shared scale/offset attributes.
- `dlh_start_capture_and_read()` starts a single conversion and waits via IRQ completion or fixed delay.

## Control Flow
Probe verifies I2C functionality, allocates/registers an IIO device, stores variant match data, optionally requests a rising-edge IRQ for conversion completion, sets up a triggered buffer, and registers the device. Direct raw reads claim direct mode, start a conversion, read the 7-byte frame, validate status byte `0x40`, and extract pressure/temp. Triggered reads capture selected channels and push a compact buffer.

## Dependencies
- I2C full master and SMBus write-byte support.
- IIO direct mode, triggered buffers, completions, and optional IRQ.
- Big-endian unaligned helpers for 24-bit samples.

## Integration Points
- OF compatibles `asc,dlhl60d` and `asc,dlhl60g` carry variant data; I2C IDs mirror those names.
- Built as `dlhl60d.o` through `CONFIG_DLHL60D`.
- Buffered path integrates with generic IIO trigger consumers.

## Risks
- IRQ wait timeout is equal to nominal conversion time, leaving little margin for scheduling or hardware variance.
- Triggered buffer pushes no timestamp channel in the static channel list, so consumers must interpret only selected data channels.
- Pressure scaling constants combine unit conversions and variant data; mistakes are hard to detect from raw counts alone.
- Status values other than `0x40` are treated as busy errors.

## Test/Build Signals
- Build requires I2C and IIO triggered-buffer support.
- Runtime tests should cover direct reads with and without IRQ, buffer capture, invalid status handling, and variant-specific scale/offset output.
