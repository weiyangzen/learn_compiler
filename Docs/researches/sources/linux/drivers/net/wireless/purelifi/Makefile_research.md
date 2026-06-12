# Research: sources/linux/drivers/net/wireless/purelifi/Makefile

## Purpose
This Makefile connects the pureLiFi vendor directory to the PLFXLC subdirectory build. It is a one-line dispatch file for the wireless driver build system.

## Important APIs/Data Structures
The build rule is `obj-$(CONFIG_PLFXLC) := plfxlc/`, which descends into `purelifi/plfxlc` when the PLFXLC driver is built-in or modular.

## Control Flow
Kbuild expands `obj-y` or `obj-m` from the `CONFIG_PLFXLC` value and includes the subdirectory in the compilation graph. No objects are compiled directly from this directory.

## Dependencies
This file depends on the Kconfig symbol `CONFIG_PLFXLC`, which is defined in `purelifi/plfxlc/Kconfig`. Actual source object lists are in `purelifi/plfxlc/Makefile`.

## Integration Points
It bridges the top-level wireless vendor build logic to the pureLiFi driver implementation. It must stay aligned with the nested Makefile and Kconfig symbol name.

## Risks
A symbol mismatch would make the driver selectable but not buildable, or buildable without a visible prompt. Because the rule uses assignment rather than accumulation, adding sibling pureLiFi drivers would require care.

## Test/Build Signals
Selecting `CONFIG_PLFXLC=m` should produce traversal into `drivers/net/wireless/purelifi/plfxlc/` and eventually build `plfxlc.ko`. With `CONFIG_PLFXLC=n`, this directory contributes no objects.
