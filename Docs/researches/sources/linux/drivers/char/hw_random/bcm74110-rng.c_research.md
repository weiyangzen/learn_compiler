# Research: sources/linux/drivers/char/hw_random/bcm74110-rng.c

## Purpose
Adds a simple FIFO-based hwrng backend for the Broadcom BCM74110 RNG block.

## Important APIs/data structures
- `struct bcm74110_priv { base }`.
- FIFO helper `bcm74110_rng_fifo_count()`.
- Main callback `bcm74110_rng_read()`.
- Global hwrng object `bcm74110_hwrng`.

## Control flow
- Probe allocates private state, maps registers, stores the private pointer in the global hwrng object, and registers it.
- Reads poll the FIFO count register; when empty, they either return immediately or sleep a few microseconds up to a bounded retry count.
- Once data exists, the driver drains up to the requested number of 32-bit words, stopping early if the FIFO unexpectedly empties.

## Dependencies
- Platform MMIO access, OF matching, and `devm_hwrng_register()`.

## Integration points
- Registers as a standard hwrng backend with no custom init/cleanup stage.
- Entire user-visible behavior is mediated through the generic `/dev/hwrng` path.

## Risks
- Uses a single static `struct hwrng`, so multiple concurrent instances would share mutable state.
- Read path is bounded by a very small underrun retry budget and may return short reads on transient starvation.

## Test/build signals
- Logs whether hwrng registration succeeded.
- Validation is straightforward: probe succeeds and FIFO-backed reads return data rather than repeated zero-length results.
