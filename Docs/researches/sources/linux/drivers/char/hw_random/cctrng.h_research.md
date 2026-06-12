# Research: sources/linux/drivers/char/hw_random/cctrng.h

## Purpose
Supplies register offsets, bit positions, and fixed-quality constants for the ARM CryptoCell TRNG driver.

## Important APIs/data structures
- Power constants `POWER_DOWN_ENABLE` / `POWER_DOWN_DISABLE`.
- Entropy estimate `CC_TRNG_QUALITY 1024`.
- Structural constants such as `CC_TRNG_NUM_OF_ROSCS`, `CC_TRNG_EHR_IN_WORDS`, and `CC_TRNG_EHR_IN_BITS`.
- Register offset and bit-shift macros for RNG, host RGF, and NVM blocks.

## Control flow
- This header has no runtime flow; `cctrng.c` consumes the offsets and bit definitions to compute masks and access fields.

## Dependencies
- Includes `<linux/bitops.h>`.
- Assumes the CryptoCell register naming convention used by `cctrng.c`.

## Integration points
- Directly shared with `cctrng.c`.
- Encodes the field definitions that drive IRQ masking, watchdog programming, EHR reads, host interrupt handling, and reset-completion detection.

## Risks
- Any stale or wrong offset/bit definition would corrupt TRNG programming and be hard to diagnose.
- The header is effectively part of the driver ABI to the hardware block, so drift from RTL/docs is high impact.

## Test/build signals
- There are no tests here; confidence comes from `cctrng.c` building and the driver behaving correctly at runtime.
- Compile-time use across many macros means typos generally surface as build or runtime register-access failures.
