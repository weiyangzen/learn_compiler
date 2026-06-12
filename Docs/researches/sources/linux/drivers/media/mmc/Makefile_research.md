# Research: sources/linux/drivers/media/mmc/Makefile

## Purpose
This Makefile always descends into the Siano MMC/SDIO media subdirectory from the media MMC driver directory.

## Important APIs/Data Structures
- `obj-y += siano/` includes the Siano subdirectory in the build traversal.

## Control Flow
There is no runtime control flow. This file controls recursive build descent.

## Dependencies
- The actual object selection happens in `drivers/media/mmc/siano/Makefile`.
- The parent media build must include the MMC directory for this line to matter.

## Integration Points
- Connects `smssdio.o` selection to the broader media build by reaching the Siano subdirectory.

## Risks
- Because descent is unconditional, the Siano subdirectory Makefile must correctly guard objects by Kconfig symbols.
- Future MMC media drivers need additional subdirectory entries here.

## Test/Build Signals
- Build with `CONFIG_SMS_SDIO_DRV=y/m` should compile `siano/smssdio.o`.
- Build with the symbol disabled should still descend but produce no Siano object.
