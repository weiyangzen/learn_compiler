# Research: sources/linux/drivers/char/hw_random/pic32-rng.c

## Purpose
Provides hwrng support for the Microchip PIC32 TRNG block. It enables the TRNG in enhanced mode, waits until the random-count register indicates a full 64-bit sample, and returns that sample from two seed registers.

## Important APIs/Data Structures
- `struct pic32_rng`: MMIO base plus embedded `struct hwrng`.
- `pic32_rng_init()`: writes `TRNGEN | TRNGMOD` to `RNGCON`.
- `pic32_rng_read()`: polls `RNGRCNT & RCNT_MASK` for `64`, then composes a `u64` from `RNGSEED2:RNGSEED1`.
- `pic32_rng_cleanup()`: disables the block by writing zero to `RNGCON`.

## Control Flow
- Probe allocates state, maps the device, enables the input clock, fills `hwrng` callbacks, and registers the device.
- `read()` loops until either a full sample is ready or timeout expires. On success it returns 8 bytes; on failure it returns `-EIO`.
- The `wait` flag controls whether polling continues, because the loop condition is `while (wait && --timeout)` after the first failed check.

## Dependencies
- Platform bus, OF matching, common clock framework, MMIO helpers, hwrng core.

## Integration Points
- OF compatible `microchip,pic32mzda-rng`.
- Integrates directly with hwrng, with no extra PM logic.

## Risks
- The code treats the destination buffer as `u64 *` without checking alignment.
- Return value on nonblocking empty reads is `-EIO` instead of zero bytes, which may be harsher than some hwrng drivers.
- No explicit quality field is set.

## Test/Build Signals
- Successful runtime requires the clock to be enabled and `RNGRCNT` to reach `64` within `RNG_TIMEOUT`.
- Probe failures surface as mapping or clock acquisition errors.
