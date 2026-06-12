# Research: sources/linux/drivers/remoteproc/pru_rproc.h

## Purpose
This header defines the firmware-provided PRU interrupt mapping format consumed by the PRU remoteproc driver. It describes how PRU system events map to PRUSS interrupt channels and host interrupts.

## Important APIs/data structures
`struct pruss_int_map` stores one mapping tuple: system event, channel, and host. `struct pru_irq_rsc` is the packed section header used in firmware `.pru_irq_map`, with a resource type, event count, and flexible array of `pruss_int_map` entries.

## Control flow
The header has no executable logic. `pru_rproc.c` reads this format during firmware parsing, validates the count and section size, and creates IRQ firmware-spec mappings during start.

## Dependencies
It relies on fixed-width integer types available from kernel includes in consumers. The header is dual-licensed GPL-2.0-only or BSD-3-Clause because the format is shared with firmware/tooling contexts.

## Integration points
The `.pru_irq_map` ELF section emitted by PRU firmware must match these structures. The PRU remoteproc driver maps each tuple through the PRUSS INTC device-tree child interrupt controller.

## Risks
The structure is packed and ABI-like; layout changes break existing firmware. `num_evts` must match the section size or the driver rejects the map. Invalid event/channel/host tuples fail IRQ mapping at start time.

## Test/build signals
Build validation comes from inclusion by `pru_rproc.c`. Runtime validation appears when firmware with `.pru_irq_map` creates expected IRQ mappings and firmware without the section still boots normally.
