# Research: sources/linux/include/linux/hw_random.h

## Purpose
This header defines the Hardware Random Number Generator driver interface. It lets device drivers register entropy sources with the kernel hwrng core and provide initialization, cleanup, read, and quality metadata.

## Important APIs/Data Structures
`struct hwrng` is the central driver descriptor. Public fields include `name`, optional `init` and `cleanup`, obsolete `data_present` and `data_read`, the preferred `read` callback, driver `priv`, and entropy `quality` in bits per 1024 bits. Private fields link the RNG into core lists and manage reference counting and asynchronous cleanup through `kref`, `work_struct`, and completions. APIs include `hwrng_register()`, `devm_hwrng_register()`, `hwrng_unregister()`, `devm_hwrng_unregister()`, `hwrng_msleep()`, and `hwrng_yield()`.

## Control Flow
A driver fills `struct hwrng` and registers it. The core calls `init` when activating the RNG, invokes `read` to fill aligned buffers of at least 32 bytes and multiples of 4, and eventually calls `cleanup` during unregister. Managed registration ties the lifecycle to a parent device. Sleep/yield helpers let read implementations wait while respecting hwrng teardown state.

## Dependencies
The header depends on completions, `kref`, core types, and workqueue type declarations. It also needs `struct device` for managed registration.

## Integration Points
It integrates with the kernel hwrng core, driver model, and randomness/entropy ingestion path. Hardware RNG device drivers implement this interface.

## Risks
Drivers must not overstate entropy quality. The new `read` callback should be used instead of obsolete callbacks. Cleanup can race with in-progress reads, so drivers should use the core-provided lifecycle helpers and respect teardown signaling. Buffer alignment and maximum-length assumptions matter for DMA or MMIO-backed RNGs.

## Test/Build Signals
Build signals include hwrng drivers using both managed and unmanaged registration. Runtime signals include successful registration, reads under blocking and nonblocking conditions, unregister while reads are pending, and entropy quality exposure through hwrng userspace/kernel interfaces.
