# Research: sources/linux/arch/um/drivers/random.c

## Purpose
UML hardware-random adapter that exposes host `/dev/random` through the Linux `hwrng` framework.

## Important APIs/data structures
Important pieces are `rng_dev_read`, `random_interrupt`, the global `struct hwrng hwrng`, and init/cleanup routines.

## Control flow
Init opens `/dev/random`, registers a read IRQ on the fd, marks SIGIO as broken if necessary, and registers an `hwrng` provider. Reads call `os_read_file`; blocking mode waits on a completion that is signaled by the read IRQ when data becomes available.

## Dependencies
Depends on host fd notification support from `irq_kern.h`/`os.h` and on the kernel hw_random framework.

## Integration points
Enabled by `CONFIG_UML_RANDOM` from the driver makefile and otherwise self-contained in this subset.

## Risks
The driver assumes host `/dev/random` semantics and uses signal-driven readiness. Mismanaged SIGIO state or incorrect cleanup can leave stale fd notifications behind.

## Test/build signals
Signals are successful hwrng registration and guest reads that either complete immediately or block until host entropy becomes available.
