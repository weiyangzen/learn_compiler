# Research: sources/linux/drivers/media/platform/ti/am437x/Makefile

## Purpose
This Makefile connects the AM437x VPFE capture driver object to its Kconfig symbol.

## Important APIs/Data Structures
The single Kbuild line `obj-$(CONFIG_VIDEO_AM437X_VPFE) += am437x-vpfe.o` builds the VPFE driver when enabled.

## Control Flow
Kbuild includes `am437x-vpfe.o` as built-in or module depending on `CONFIG_VIDEO_AM437X_VPFE`.

## Dependencies
It depends on `VIDEO_AM437X_VPFE` being defined by the AM437x Kconfig and on `am437x-vpfe.c` plus its headers being available in the directory.

## Integration Points
This file is reached by the parent TI Makefile. It is the build link for the capture implementation that registers the `vpfe` platform driver.

## Risks
There is no composite object list here, so all implementation must live in `am437x-vpfe.c` or be linked elsewhere through standard kernel objects. Renaming the source file or symbol requires updating this line.

## Test/Build Signals
Successful compile with `CONFIG_VIDEO_AM437X_VPFE=m` should produce the `am437x-vpfe` module.
