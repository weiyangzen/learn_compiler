# Research: sources/linux/drivers/crypto/hisilicon/trng/Makefile

## Purpose
This Makefile fragment wires the HiSilicon TRNG driver into the kernel build. It declares the module object name and the source file composition for the `CONFIG_CRYPTO_DEV_HISI_TRNG` configuration option.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_HISI_TRNG) += hisi-trng-v2.o` conditionally builds the driver when the Kconfig symbol is enabled.
- `hisi-trng-v2-objs = trng.o` states that the resulting module/object is composed solely of `trng.o`.

## Control Flow
- There is no runtime control flow. Build control flow is simple: if `CONFIG_CRYPTO_DEV_HISI_TRNG` is `y` or `m`, the build system includes `hisi-trng-v2.o`; otherwise it is omitted.

## Dependencies
- Depends on the existence of `trng.c` compiling into `trng.o`.
- Depends on a higher-level Kconfig symbol named `CONFIG_CRYPTO_DEV_HISI_TRNG`, defined outside this file.

## Integration Points
- Integrates the TRNG runtime implementation in `trng.c` with the kernel Kbuild system.
- The module name `hisi-trng-v2` becomes the build artifact that carries the platform driver and crypto/hwrng registration logic implemented in `trng.c`.

## Risks
- If the configuration symbol is renamed or removed without updating this file, the driver will silently stop building.
- Because only one object file is listed, any future source split requires updating this fragment or symbols will fail to link.

## Test/Build Signals
- The primary build signal is whether `hisi-trng-v2.o` appears in the build when `CONFIG_CRYPTO_DEV_HISI_TRNG` is enabled.
- Link failures against unresolved TRNG symbols would indicate drift between this fragment and the implementation layout.

