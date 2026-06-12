# Research: sources/linux/drivers/crypto/stm32/Makefile

## Purpose
This file is the local kbuild mapping for the STM32 crypto driver directory. It ties the Kconfig symbols from the sibling `Kconfig` file to the actual object files that implement the drivers.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_STM32_HASH) += stm32-hash.o`
- `obj-$(CONFIG_CRYPTO_DEV_STM32_CRYP) += stm32-cryp.o`

These are standard kbuild object-selection assignments rather than runtime APIs, but they are the critical build data structure for this directory.

## Control Flow
At build time, kbuild expands `obj-$(CONFIG_...)` based on the configuration state. If `CONFIG_CRYPTO_DEV_STM32_HASH` is `y` or `m`, `stm32-hash.o` is added to the built-in object list or module object list respectively. The same pattern applies to `stm32-cryp.o` and `CONFIG_CRYPTO_DEV_STM32_CRYP`. If either symbol is unset, the corresponding source file is ignored by this directory’s build.

## Dependencies
- `CONFIG_CRYPTO_DEV_STM32_HASH` and `CONFIG_CRYPTO_DEV_STM32_CRYP`, defined in the adjacent Kconfig file.
- Source files [stm32-hash.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/crypto/stm32/stm32-hash.c) and [stm32-cryp.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/crypto/stm32/stm32-cryp.c).
- The Linux kbuild system’s standard `obj-*` evaluation rules.

## Integration Points
- Serves as the bridge between configuration and compilation for the STM32 crypto directory.
- Encodes the fact that this directory contains exactly two independently configurable driver objects: one hash driver and one cipher/AEAD driver.
- Matches the runtime split seen in the sources, where the hash and cryp drivers each have their own platform driver, algorithm registration tables, and PM handling.

## Risks
- The file is intentionally minimal; any future source additions in this directory must be reflected here or they will never build.
- There is no composite object or shared helper object listed here, so shared code must live in headers or in other already-built objects.
- Kconfig/Makefile drift would be easy to miss because the file has only two lines of object mapping.

## Test/Build Signals
- The primary signal is whether `make` produces `stm32-hash.o` and/or `stm32-cryp.o` when the matching config symbols are enabled.
- Failure to compile one object while the other builds usually points back to the corresponding source file or selected dependencies, not to this Makefile itself.
