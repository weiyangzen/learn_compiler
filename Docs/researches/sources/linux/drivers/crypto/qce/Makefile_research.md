# Research: sources/linux/drivers/crypto/qce/Makefile

## Purpose
Describes how the Qualcomm Crypto Engine (QCE) driver is assembled from shared core objects and optional algorithm modules under Kconfig control.

## Important APIs/Data Structures
- Build targets:
  - `obj-$(CONFIG_CRYPTO_DEV_QCE) += qcrypto.o`
  - `qcrypto-objs := core.o common.o dma.o`
  - `qcrypto-$(CONFIG_CRYPTO_DEV_QCE_SHA) += sha.o`
  - `qcrypto-$(CONFIG_CRYPTO_DEV_QCE_SKCIPHER) += skcipher.o`
  - `qcrypto-$(CONFIG_CRYPTO_DEV_QCE_AEAD) += aead.o`

## Control Flow
- Enabling `CONFIG_CRYPTO_DEV_QCE` always links the platform/core, register-programming, and DMA support objects.
- Per-algorithm Kconfig symbols append the hash, skcipher, and AEAD implementation objects into the single `qcrypto.o` composite module.

## Dependencies
- Depends on Kbuild and the corresponding Kconfig symbols for QCE support.
- Implies that `core.c`, `common.c`, and `dma.c` are foundational for every enabled QCE variant.

## Integration Points
- Mirrors the runtime `qce_ops[]` design in `core.c`, where optional algorithm families are conditionally present.
- Ties the algorithm source files into one platform driver rather than separate modules.

## Risks
- Misaligned Kconfig/object assumptions would break the compile if `core.c` referenced ops for an algorithm object that was not built, though the C code also uses `#ifdef` guards.
- Small file, but it controls whether registration code is present at all.

## Test/Build Signals
- Build signal is whether `qcrypto.o` links with the requested algorithm objects.
- Configuration matrix testing should cover base-only, hash-only, skcipher-only, and AEAD-enabled builds because the object composition changes with Kconfig.
