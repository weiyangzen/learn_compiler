# Research: sources/linux/drivers/crypto/caam/jr.h

## Purpose
This header exposes the minimal public API of the CAAM Job Ring backend to other CAAM modules.

## Important APIs/Data Structures
- `caam_jr_alloc()`: borrow a job-ring device.
- `caam_jr_free()`: release a previously borrowed job ring.
- `caam_jr_enqueue()`: submit a job descriptor and completion callback.

## Control Flow
The runtime logic is implemented in `jr.c`. Users include this header, acquire a JR, submit work, and release the JR after use.

## Dependencies
- Requires `struct device`, `u32`, and callback types to be visible from includers.

## Integration Points
- Used by RNG, PRNG, split-key generation, and many CAAM crypto algorithm implementations.

## Risks
- The API is intentionally low-level: callers must supply DMA-safe descriptors and understand asynchronous completion conventions.

## Test/Build Signals
- Build/link signal is successful resolution against `jr.c` exports.
