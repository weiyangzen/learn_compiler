# Research: sources/linux/drivers/media/radio/si470x/radio-si470x-i2c.c

## Purpose
This file implements the I2C transport driver for Si470x FM receivers, adapting I2C register access and GPIO/IRQ handling to the shared Si470x common V4L2 implementation.

## Important APIs/Data Structures
- `si470x_get_register()`, `si470x_set_register()`, and `si470x_get_all_registers()` implement big-endian I2C register transfers.
- Module parameters `radio_nr`, `rds_buf`, and `max_rds_errors` configure radio minor and RDS buffering/error policy.
- `si470x_i2c_interrupt()` handles seek/tune completion and RDS block ingestion.
- Probe fills the common `struct si470x_device` bus callbacks and video template fields.

## Control Flow
Probe allocates managed state, registers V4L2/control handlers, optionally asserts a reset GPIO, powers the chip, reads all registers, warns on old firmware, sets an initial frequency, allocates the RDS buffer, requests a threaded IRQ, and registers the radio node. First open starts the radio and enables RDS/STC GPIO interrupts; final release stops it. IRQ handling updates status/RDS registers, completes pending tune/seek waits, formats four RDS blocks, and wakes readers.

## Dependencies
The driver depends on I2C, optional firmware-node reset GPIO, threaded IRQ support, V4L2, and the common Si470x helper exported symbols.

## Integration Points
It registers as I2C device ID `si470x` and OF compatible `silabs,si470x`. The shared common file supplies the V4L2 ioctls and radio template, while this file supplies register I/O, querycap, open/release, interrupt-driven RDS, suspend, and resume.

## Risks
The RDS interrupt path writes the ring buffer without an explicit lock in this file, relying on simple indexes and broader device serialization. Client IRQ must be valid for RDS/tune completions. The source snapshot shows a duplicated assignment line in the block-B error path, which is a source-quality/build risk.

## Test/Build Signals
Build coverage should include I2C, OF, PM sleep, and common Si470x as module/built-in. Runtime tests should verify reset GPIO behavior, firmware warning path, IRQ-driven tune completion, RDS buffering/error flags, suspend/resume power state, and remove cleanup.
