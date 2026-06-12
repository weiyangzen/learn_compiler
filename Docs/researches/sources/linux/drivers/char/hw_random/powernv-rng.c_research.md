# Research: sources/linux/drivers/char/hw_random/powernv-rng.c

## Purpose
Wraps POWER bare-metal architectural random support (`pnv_get_random_long()`) as an hwrng device for PowerNV systems.

## Important APIs/Data Structures
- Global `struct hwrng powernv_hwrng`.
- `powernv_rng_read()`: fills the caller buffer with as many `unsigned long` values as fit by repeatedly calling `pnv_get_random_long()`.
- `powernv_rng_probe()`: registers the shared hwrng and normalizes `-EEXIST` to `-ENODEV` to ignore duplicate devices.

## Control Flow
- Probe registers a single hwrng device for the first matching platform device.
- Reads compute `len = max / sizeof(unsigned long)` and write that many machine-word random values into the destination buffer.
- There is no init/cleanup path because the entropy source is exposed as an architectural service.

## Dependencies
- PowerNV architecture support and `asm/archrandom.h`.
- OF compatible `ibm,power-rng`.

## Integration Points
- Platform driver `powernv_rng`.
- Hwrng registration is intentionally singleton-like despite possible multiple matching devices.

## Risks
- Assumes `rng_buffer_size()` is at least `sizeof(unsigned long)`; that invariant is only documented in a comment.
- Ignores `wait`; availability is entirely delegated to the architectural helper.
- Duplicate devices are silently ignored after mapping `-EEXIST` to `-ENODEV`.

## Test/Build Signals
- Successful probe logs `Registered powernv hwrng.`.
- Runtime health mainly depends on the platform architectural random primitive being present and functioning.
