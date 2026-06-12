# Research: sources/linux/drivers/char/hw_random/pseries-rng.c

## Purpose
Implements the IBM pSeries virtualized hardware RNG by issuing the `H_RANDOM` hypercall and exposing the returned 64-bit value through hwrng.

## Important APIs/Data Structures
- Global `struct hwrng pseries_rng`.
- `pseries_rng_read()`: calls `plpar_hcall(H_RANDOM, ...)`, copies 8 bytes to the caller, and returns either 8 or `-EIO`.
- `pseries_rng_get_desired_dma()`: mandatory VIO hook returning zero because this driver does not use DMA.
- `struct vio_driver pseries_rng_driver`.

## Control Flow
- Module init registers the VIO driver.
- `pseries_rng_probe()` calls `hwrng_register()` on the global device; remove unregisters it.
- Each read performs one hypercall and returns a single 64-bit chunk.

## Dependencies
- VIO bus and Power hypervisor interface via `plpar_hcall`.
- VIO IDs `ibm,random-v1` / `ibm,random`.

## Integration Points
- Virtual I/O driver rather than platform driver.
- Hwrng core integration is direct and synchronous.

## Risks
- Uses global `hwrng` state, so multiple interface instances are not independently represented.
- Hypercall failure is only logged ratelimited and returned as `-EIO`.
- Throughput is capped to 8 bytes per hypercall.

## Test/Build Signals
- Module init logs `Registering IBM pSeries RNG driver`.
- Functional runtime requires the VIO device IDs and working `H_RANDOM` hypercall support.
