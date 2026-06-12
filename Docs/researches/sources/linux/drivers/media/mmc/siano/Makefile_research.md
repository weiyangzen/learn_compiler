# Research: sources/linux/drivers/media/mmc/siano/Makefile

## Purpose
This Makefile builds the Siano SDIO transport object and adds the include path for common Siano headers.

## Important APIs/Data Structures
- `obj-$(CONFIG_SMS_SDIO_DRV) += smssdio.o` selects the SDIO driver object.
- `ccflags-y += -I $(srctree)/drivers/media/common/siano` exposes common Siano core headers.

## Control Flow
There is no runtime control flow. The file is a build-time mapping from Kconfig to objects and include paths.

## Dependencies
- Controlled by `CONFIG_SMS_SDIO_DRV`.
- Requires common Siano headers such as `smscoreapi.h`, `sms-cards.h`, and endian helpers.

## Integration Points
- Connects the SDIO transport to the common Siano MDTV core selected by Kconfig.
- Ensures `smssdio.c` can include common code without using relative include paths.

## Risks
- If common Siano include locations change, this include path must be updated.
- The object selection relies on Kconfig to select the common core; the Makefile does not add common objects directly.

## Test/Build Signals
- Build with `CONFIG_SMS_SDIO_DRV=m` should produce `smssdio.ko` with common Siano symbols resolved.
- Build with the symbol disabled should produce no object from this directory.
