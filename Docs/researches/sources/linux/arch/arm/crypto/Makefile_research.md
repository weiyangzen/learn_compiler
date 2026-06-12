# Research: sources/linux/arch/arm/crypto/Makefile

## Purpose
Maps ARM crypto Kconfig symbols to the actual object lists that implement each accelerated algorithm family.

## Important APIs/data structures
- `obj-$(CONFIG_CRYPTO_AES_ARM_BS) += aes-arm-bs.o`
- `obj-$(CONFIG_CRYPTO_AES_ARM_CE) += aes-arm-ce.o`
- `obj-$(CONFIG_CRYPTO_GHASH_ARM_CE) += ghash-arm-ce.o`
- Composite object definitions tying each module to a `*-core.o` assembly file and `*-glue.o` C file.

## Control flow
During Kbuild evaluation, enabled config symbols pull in the corresponding composite objects. Each composite links the low-level SIMD/crypto assembly routines with the C registration/walker logic.

## Dependencies
Depends entirely on the three Kconfig symbols declared in `Kconfig` and on the presence of the six source files listed in the composite assignments.

## Integration points
This is the build-time join point between ARM crypto config and CryptoAPI module implementation. It determines which modules expose the algorithms registered by the glue files.

## Risks
Build breakage occurs if any core/glue object pair diverges from these names. There is no conditional feature filtering here; runtime capability checks remain the glue code’s responsibility.

## Test/build signals
Successful object generation for `aes-arm-bs.o`, `aes-arm-ce.o`, and `ghash-arm-ce.o` is the direct build signal. No runtime logic exists in this file.
