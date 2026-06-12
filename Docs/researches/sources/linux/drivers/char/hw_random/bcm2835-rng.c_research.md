# Research: sources/linux/drivers/char/hw_random/bcm2835-rng.c

## Purpose
Implements the Broadcom BCM2835/BCM63xx/NSP RNG backend, handling endian quirks, optional clock/reset control, warmup configuration, and FIFO draining.

## Important APIs/data structures
- `struct bcm2835_rng_priv { rng, base, mask_interrupts, clk, reset }`.
- Endian-aware MMIO helpers `rng_readl()` and `rng_writel()`.
- Lifecycle hooks `bcm2835_rng_init()`, `bcm2835_rng_cleanup()`, `bcm2835_rng_read()`.
- OF variant data `struct bcm2835_rng_of_data`.

## Control flow
- Probe maps MMIO, obtains optional clock/reset controls, loads OF variant data, binds callbacks, and registers the hwrng.
- `init()` enables the clock, optionally resets the block, optionally masks interrupts for NSP-like variants, writes a warmup count, and enables generation.
- `read()` waits until the status FIFO-count field is nonzero, then drains up to the caller buffer size in 32-bit words.
- `cleanup()` disables the hardware and turns off the clock.

## Dependencies
- Platform MMIO access, optional clock/reset frameworks, OF match data, and hwrng registration.
- Supports multiple SoC variants through compatible strings and platform IDs.

## Integration points
- Uses `hwrng_yield()` while waiting so the generic core can abort on unregister.
- Variant match data toggles interrupt masking for specific Broadcom families.

## Risks
- Returns data only in 32-bit chunks.
- Assumes warmup and optional reset are sufficient to avoid weak early entropy.
- Global static behavior is correct only if the SoC description chooses the right `mask_interrupts` variant.

## Test/build signals
- Runtime signals include registration success/failure logs.
- Practical validation is successful probe plus repeated nonzero word reads across supported endian/platform combinations.
