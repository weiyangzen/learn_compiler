# Research: sources/linux/drivers/crypto/starfive/Makefile

## Purpose
This Makefile connects the `CRYPTO_DEV_JH7110` Kconfig symbol to the actual StarFive crypto driver objects. It defines the final module object name and enumerates the source files linked into that module.

## Important APIs and Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_JH7110) += jh7110-crypto.o`: builds the composite object when the Kconfig symbol is enabled.
- `jh7110-crypto-objs := jh7110-cryp.o jh7110-hash.o jh7110-rsa.o jh7110-aes.o`: lists the constituent implementation units for core probe logic, hash, RSA, and AES support.

## Control Flow
At build time, if `CONFIG_CRYPTO_DEV_JH7110` is set, Kbuild aggregates the listed object files into `jh7110-crypto.o`, which then becomes the module named in Kconfig. This file has no runtime behavior, but it determines which code participates in probe, algorithm registration, and acceleration features.

## Dependencies
- `CONFIG_CRYPTO_DEV_JH7110` from the companion Kconfig.
- Presence of `jh7110-cryp.c`, `jh7110-hash.c`, `jh7110-rsa.c`, and `jh7110-aes.c` in the same directory.
- Standard Kbuild object aggregation behavior.

## Integration Points
- Confirms that `jh7110-cryp.c` is the platform/core wrapper while algorithm implementations are split by family.
- Confirms that the subset covered here is only part of the module; `jh7110-aes.c` depends on functions and structures provided by `jh7110-cryp.c` and `jh7110-cryp.h`, while hash/RSA pieces are linked in from sibling files not included in this work item.

## Risks
- The object list is a coupling point: renaming or splitting implementation files requires matching updates here or the build silently loses features.
- This subset-specific review can only see AES/core/header pieces, so unresolved symbol relationships to `jh7110-hash.o` and `jh7110-rsa.o` remain an integration consideration.

## Test and Build Signals
- Build signal: exactly one module object is produced for the whole StarFive crypto block.
- Feature signal: the presence of hash and RSA object files corroborates the Kconfig help text’s broader functionality claims.
