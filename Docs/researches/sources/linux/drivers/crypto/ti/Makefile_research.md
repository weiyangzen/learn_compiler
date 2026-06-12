# Research: sources/linux/drivers/crypto/ti/Makefile

## Purpose
Connects the TI DTHE V2 crypto driver configuration symbol to the object files that implement it.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_TI_DTHEV2) += dthev2.o`: Kbuild entry enabling the TI driver.
- `dthev2-objs := dthev2-common.o dthev2-aes.o`: composite object list for the final driver.

## Control Flow
- During Kbuild evaluation, enabling `CONFIG_CRYPTO_DEV_TI_DTHEV2` causes `dthev2.o` to be built and linked from the common support file and AES implementation file.
- No runtime logic lives here; it purely controls object composition.

## Dependencies
- The `CRYPTO_DEV_TI_DTHEV2` Kconfig symbol from the neighboring `Kconfig`.
- Source files `dthev2-common.c` and `dthev2-aes.c` elsewhere in the same directory.

## Integration Points
- Encodes the split between shared TI DTHE infrastructure and AES/mode-specific implementation.
- Determines whether the rest of the kernel can probe the TI DTHE V2 driver at all.

## Risks
- If implementation files are renamed or split further, this Makefile must be kept in sync or the driver will fail to link.
- Because only two objects are listed, omissions are easy to miss until a symbol becomes undefined at link time.

## Test/Build Signals
- Link-time resolution of `dthev2.o` is the primary signal.
- Runtime signals depend on the resulting module probing successfully, but that behavior is outside this file.
