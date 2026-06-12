# Research: sources/linux/drivers/crypto/stm32/Kconfig

## Purpose
This file defines the Kconfig entries that gate compilation of the STM32 crypto accelerator drivers in this directory. It exposes one option for the HASH accelerator and one for the CRYP accelerator, along with the crypto-framework dependencies each implementation needs.

## Important APIs/Data Structures
- `config CRYPTO_DEV_STM32_HASH`: build-time option for `stm32-hash.c`.
- `config CRYPTO_DEV_STM32_CRYP`: build-time option for `stm32-cryp.c`.
- `depends on` clauses: architecture and DMA availability filters.
- `select` clauses: automatic enablement of required crypto framework pieces such as `CRYPTO_ENGINE`, digest algorithms, and DES library support.

## Control Flow
There is no runtime control flow in this file. Its effect is purely build-time: when `CRYPTO_DEV_STM32_HASH` is enabled, the kernel build can compile the STM32 hash accelerator object, and the required hash framework symbols are selected automatically. When `CRYPTO_DEV_STM32_CRYP` is enabled, the build can compile the STM32 cipher/AEAD accelerator object and pulls in the crypto engine plus DES helper library support.

The HASH option is stricter about prerequisites: it depends on `ARCH_STM32 || ARCH_U8500` and `HAS_DMA`, and selects digest families `MD5`, `SHA1`, `SHA256`, `SHA512`, and `SHA3` in addition to `CRYPTO_HASH` and `CRYPTO_ENGINE`. The CRYP option depends only on STM32/U8500 architecture and selects `CRYPTO_HASH`, `CRYPTO_ENGINE`, and `CRYPTO_LIB_DES`.

## Dependencies
- Kconfig symbols `ARCH_STM32`, `ARCH_U8500`, and `HAS_DMA`.
- Crypto framework symbols `CRYPTO_HASH`, `CRYPTO_ENGINE`, `CRYPTO_MD5`, `CRYPTO_SHA1`, `CRYPTO_SHA256`, `CRYPTO_SHA512`, `CRYPTO_SHA3`, and `CRYPTO_LIB_DES`.
- Directory `Makefile`, which consumes these config symbols to decide which objects to build.

## Integration Points
- Directly controls whether [stm32-hash.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/crypto/stm32/stm32-hash.c) and [stm32-cryp.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/crypto/stm32/stm32-cryp.c) can be compiled into the kernel or modules.
- Encodes architectural support expectations for STM32 and Ux500 platforms, matching the compatible tables seen in the driver sources.
- Supplies framework prerequisites so the driver source can call crypto engine, ahash, skcipher, and AEAD helpers without additional per-object Kconfig plumbing.

## Risks
- `CRYPTO_DEV_STM32_CRYP` does not explicitly depend on `HAS_DMA` even though the implementation contains DMA setup paths; the source does have CPU/interrupt fallback paths, but build-time expectations are looser than for HASH.
- `select CRYPTO_HASH` under CRYP is broader than the file’s main role as a cipher/AEAD driver, but it likely reflects shared crypto framework usage.
- Kconfig says the HASH driver supports STM32 hash accelerators generally, while the source narrows exact algorithm coverage by SoC-compatible data at runtime.

## Test/Build Signals
- Successful menuconfig visibility on STM32/U8500 architectures is the first build signal.
- Enabling `CRYPTO_DEV_STM32_HASH=m/y` should produce `stm32-hash.o`; enabling `CRYPTO_DEV_STM32_CRYP=m/y` should produce `stm32-cryp.o` per the local Makefile.
- Missing selected crypto symbols would indicate Kconfig drift, but this file already selects the major framework pieces those drivers reference.
