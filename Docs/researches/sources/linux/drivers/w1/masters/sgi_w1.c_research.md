# Research: sources/linux/drivers/w1/masters/sgi_w1.c

## Purpose
This file implements a W1 master for SGI ASIC 1-Wire hardware. It programs a memory-mapped master control register with pulse and sample timings for reset and touch-bit operations.

## Important APIs/data structures
`struct sgi_w1_device` stores the MMIO control register, `struct w1_bus_master`, and optional device id string. Macros define the read-data and done bits plus `MCR_PACK(pulse, sample)`, which encodes timing fields written to the control register. W1 callbacks are `sgi_w1_reset_bus()` and `sgi_w1_touch_bit()`.

## Control flow
Probe allocates state, maps the platform resource, fills W1 master callbacks, optionally copies platform data `dev_id` into the bus master, stores driver data, and registers the W1 master. Reset writes a long pulse/sample timing, waits until `MCR_DONE`, delays for recovery, and returns the sampled read data bit. Touch-bit writes timing for either read/write-one or write-zero, waits for completion, and adds recovery delay after read/write-one slots.

## Dependencies
The driver depends on platform device resources, MMIO read/write accessors, microsecond delay, optional `linux/platform_data/sgi-w1.h`, and W1 core registration.

## Integration points
Kconfig `W1_MASTER_SGI` selects this object. Board/platform data may provide a stable `dev_id` for the W1 master. The W1 core performs higher-level bus operations through reset and touch-bit callbacks.

## Risks
`sgi_w1_wait()` busy-waits indefinitely for `MCR_DONE`, so broken hardware can hang the caller. Timing constants are hardcoded and hardware-specific. The driver has no OF match table in this file, so binding depends on platform device registration by name and optional platform data.

## Test/build signals
Build with `CONFIG_W1_MASTER_SGI`. Runtime signals include successful platform probe, MMIO mapping, W1 master registration, reset/touch operations completing with `MCR_DONE`, and correct optional `dev_id` exposure.
