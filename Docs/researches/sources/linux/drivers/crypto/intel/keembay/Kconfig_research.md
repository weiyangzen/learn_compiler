# Research: sources/linux/drivers/crypto/intel/keembay/Kconfig

## Purpose
This Kconfig file defines the feature surface for Intel Keem Bay OCS crypto support. It splits the subsystem into AES/SM4, ECC, and HCU hash drivers, with optional subfeatures for ECB/CTS and SHA224/HMAC-SHA224.

## Important APIs/Data Structures
- `CRYPTO_DEV_KEEMBAY_OCS_AES_SM4` enables symmetric cipher and AEAD acceleration using the Crypto Engine framework.
- `CRYPTO_DEV_KEEMBAY_OCS_ECC` enables ECDH acceleration and selects `CRYPTO_ECDH`.
- `CRYPTO_DEV_KEEMBAY_OCS_HCU` enables hash/HMAC acceleration and selects `CRYPTO_HASH`.
- Boolean child options gate less-recommended modes: ECB/CTS for AES/SM4 and SHA224/HMAC-SHA224 for HCU.

## Control Flow
- The top-level tristates control which composite objects the sibling Makefile builds.
- Optional booleans compile extra algorithm registrations in the core driver sources through `#ifdef CONFIG_...` blocks.

## Dependencies
- Hardware-facing drivers depend on `HAS_IOMEM`, `OF`, `ARCH_KEEMBAY || COMPILE_TEST`, and `CRYPTO_ENGINE` where relevant.
- Crypto framework dependencies are pulled in with `select`.

## Integration Points
- The help text closely matches the algorithms registered in `keembay-ocs-aes-core.c`, `keembay-ocs-ecc.c`, and `keembay-ocs-hcu-core.c`.
- The configuration layout documents intended usage guidance: ECB, CTS, and SHA224 variants are supported but discouraged.

## Risks
- Because mode availability is split across several booleans, test coverage can easily miss conditional algorithm tables.
- `COMPILE_TEST` again allows build coverage on non-Keem Bay systems, but only device-tree-backed platform instantiation makes the code runnable.

## Test/Build Signals
- Enabling each symbol should cause the matching module/object in the local Makefile to build.
- Toggling the optional booleans should alter the set of Crypto API aliases compiled into the drivers.
- Runtime validation is the appearance of registered `*-keembay-ocs` algorithms and successful platform-driver probing against OF compatibles.
