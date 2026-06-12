# Research: sources/linux/drivers/net/ethernet/aquantia/Makefile

## Purpose
Connects the aQuantia Ethernet vendor directory to the Atlantic AQtion driver build.

## Important APIs/Data Structures
The only build rule is `obj-$(CONFIG_AQTION) += atlantic/`, which delegates all AQtion object selection to the `atlantic` subdirectory when the Kconfig symbol is enabled.

## Control Flow
During kbuild traversal, this Makefile either descends into `atlantic/` for built-in/module compilation or skips it entirely, based on `CONFIG_AQTION`.

## Dependencies
Depends on the kernel kbuild system and the `AQTION` Kconfig symbol defined in the sibling Kconfig file.

## Integration Points
This file is the build integration point between the generic Ethernet vendor tree and `drivers/net/ethernet/aquantia/atlantic/Makefile`.

## Risks
Because all implementation objects are below `atlantic/`, an incorrect symbol name or subdirectory path would silently omit the driver from builds. The file has no feature-specific logic; optional objects must be controlled below.

## Test/Build Signals
Build verification is straightforward: with `CONFIG_AQTION=m`, kbuild should enter `atlantic/` and emit `atlantic.ko`; with the symbol disabled, no Atlantic objects should be compiled.
