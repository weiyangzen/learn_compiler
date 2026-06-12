# Research: sources/linux/drivers/crypto/allwinner/sun8i-ss/Makefile

## Purpose
Defines how the Allwinner SecuritySystem driver is assembled. It makes `sun8i-ss.o` from the core and cipher objects unconditionally, then conditionally adds PRNG and hash support based on Kconfig symbols.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_SUN8I_SS) += sun8i-ss.o`: top-level module composition.
- `sun8i-ss-y += sun8i-ss-core.o sun8i-ss-cipher.o`: base object list.
- `sun8i-ss-$(CONFIG_CRYPTO_DEV_SUN8I_SS_PRNG)` and `sun8i-ss-$(CONFIG_CRYPTO_DEV_SUN8I_SS_HASH)`: feature-driven object inclusion.

## Control Flow
The Makefile has no runtime control flow, but it determines which code paths can exist in a kernel build. Cipher/core support is always present when the driver is enabled; PRNG and hash code are absent unless their corresponding config options are on, which also changes what `sun8i-ss-core.c` can register at runtime.

## Dependencies
Depends on Kbuild and the Kconfig symbols defined elsewhere in the kernel tree. Runtime dependencies implied by this file include `crypto_engine`, RNG, and hash support only when the optional objects are compiled in.

## Integration Points
- Controls whether `sun8i_ss_prng_*` and `sun8i_ss_hash_*` symbols are linked into the final driver.
- Aligns with the `#ifdef CONFIG_CRYPTO_DEV_SUN8I_SS_PRNG/HASH` registration blocks in `sun8i-ss-core.c`.

## Risks
Feature skew is the main risk: the core file contains conditional registration blocks that must stay in sync with these object selections. If a symbol is enabled in code but omitted from the object list, link failures follow; if the reverse happens, dead code accumulates.

## Test/Build Signals
This file is itself a build signal. Successful linkage of `sun8i-ss.o` with or without optional feature objects validates symbol wiring. Configuration changes that enable PRNG or hash should produce additional algorithm registration logs at runtime.
