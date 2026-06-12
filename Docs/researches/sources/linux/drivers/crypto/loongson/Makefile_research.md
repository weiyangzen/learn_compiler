# Research: sources/linux/drivers/crypto/loongson/Makefile

## Purpose
This Makefile hooks the Loongson RNG driver into kbuild.

## Important APIs / Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_LOONGSON_RNG) += loongson-rng.o` is the only build rule.

## Control Flow
If the Kconfig symbol is enabled, kbuild compiles and links `loongson-rng.o`.

## Dependencies
- Linux kbuild and the matching Kconfig symbol.

## Integration Points
- Direct build bridge from `CRYPTO_DEV_LOONGSON_RNG` to the driver implementation file.

## Risks
- Minimal file; the main risk is symbol drift between Kconfig and Makefile names.

## Test / Build Signals
- Presence or absence of `loongson-rng.o` in the build is the primary signal.
