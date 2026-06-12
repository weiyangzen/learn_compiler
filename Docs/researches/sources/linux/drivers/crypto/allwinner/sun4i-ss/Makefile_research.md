# Research: sources/linux/drivers/crypto/allwinner/sun4i-ss/Makefile

## Purpose
Defines the object composition for the `sun4i-ss` driver.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_SUN4I_SS) += sun4i-ss.o`
- `sun4i-ss-y += sun4i-ss-core.o sun4i-ss-hash.o sun4i-ss-cipher.o`
- `sun4i-ss-$(CONFIG_CRYPTO_DEV_SUN4I_SS_PRNG) += sun4i-ss-prng.o`

## Control Flow
Build-time only. Kbuild always aggregates core, hash, and cipher support into `sun4i-ss.o` when the main symbol is enabled, and conditionally adds PRNG support.

## Dependencies
Depends on `CONFIG_CRYPTO_DEV_SUN4I_SS` and optional `CONFIG_CRYPTO_DEV_SUN4I_SS_PRNG`.

## Integration Points
Connects the implementation split across `sun4i-ss-core.c`, `sun4i-ss-hash.c`, `sun4i-ss-cipher.c`, and optionally `sun4i-ss-prng.c`.

## Risks
Object aggregation order matters if one file provides symbols consumed by another, so edits should preserve the current link composition unless there is a clear reason to change it.

## Test/Build Signals
Expected signals are presence of the combined `sun4i-ss.o` and optional inclusion of PRNG support when the extra config symbol is set.
