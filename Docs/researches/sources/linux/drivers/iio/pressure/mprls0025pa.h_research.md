# Research: sources/linux/drivers/iio/pressure/mprls0025pa.h

## Purpose
This header defines the shared data model and transport contract for Honeywell MPRLS0025PA-family pressure sensor bus wrappers and the common core.

## Important APIs/Data Structures
It defines command constants such as `MPR_CMD_NOP`, `MPR_CMD_SYNC`, packet lengths, and `MPR_MEASUREMENT_RD_SIZE`. `enum mpr_func_id` represents transfer functions A/B/C. `struct mpr_data` stores device state, pressure range/scaling fields, GPIO/IRQ completion state, IIO buffer sample layout, and aligned RX/TX buffers. `struct mpr_ops` provides transport `read` and `write` callbacks.

## Control Flow
The header has no runtime control flow. It enables bus wrappers to call `mpr_common_probe(dev, ops, irq)` and lets the core call back into bus-specific read/write routines for command and response packets.

## Dependencies
It depends on completions, mutexes, Linux types, and IIO alignment constants. It forward-declares `struct device` and the MPR operation/data structures for cross-file use.

## Integration Points
`mprls0025pa_i2c.c` and `mprls0025pa_spi.c` include this header to supply bus callbacks. The common core includes it to implement IIO registration and conversion logic around the shared `struct mpr_data`.

## Risks
The `read`/`write` callback arguments carry both command and packet length but each transport interprets them differently. Callers must respect `MPR_MEASUREMENT_RD_SIZE` and buffer alignment because the buffers are embedded in `struct mpr_data`.

## Test/Build Signals
Compilation of the core and both wrappers validates callback signatures, packet constants, and struct layout. Linkage depends on `mpr_common_probe()` being exported in the Honeywell MPR namespace.

