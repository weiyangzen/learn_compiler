# Research: sources/linux/drivers/crypto/allwinner/sun8i-ce/Makefile

## Purpose
Defines object composition for the Allwinner sun8i Crypto Engine driver.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_SUN8I_CE) += sun8i-ce.o`
- `sun8i-ce-y += sun8i-ce-core.o sun8i-ce-cipher.o`
- Optional additions controlled by `CONFIG_CRYPTO_DEV_SUN8I_CE_HASH`, `CONFIG_CRYPTO_DEV_SUN8I_CE_PRNG`, and `CONFIG_CRYPTO_DEV_SUN8I_CE_TRNG`

## Control Flow
Build-time only. Kbuild always includes core and cipher support for the main symbol and appends optional feature objects based on subordinate config symbols.

## Dependencies
Depends on the Kconfig symbols declared in `drivers/crypto/allwinner/Kconfig`.

## Integration Points
Connects the sun8i CE implementation split between core, cipher, and optional hash/PRNG/TRNG files. In this subset, `sun8i-ce-cipher.c` is always part of the base engine build.

## Risks
The aggregate-object pattern means optional features change the final link composition of `sun8i-ce.o`. A bad Makefile edit could produce link failures or missing runtime functionality.

## Test/Build Signals
Expected signals are successful construction of `sun8i-ce.o` and optional inclusion of hash/PRNG/TRNG code when those config symbols are enabled.
