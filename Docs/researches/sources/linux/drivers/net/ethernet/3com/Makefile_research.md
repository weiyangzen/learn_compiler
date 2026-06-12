# Research: sources/linux/drivers/net/ethernet/3com/Makefile

## Purpose

This Makefile maps 3Com Ethernet Kconfig symbols to the object files built by Kbuild. It is the build glue for the drivers in the 3Com vendor directory.

## Important APIs/Data Structures

- `obj-$(CONFIG_EL3) += 3c509.o` builds EtherLink III support.
- `obj-$(CONFIG_VORTEX) += 3c59x.o` builds the Vortex/Boomerang 3c59x driver.
- `obj-$(CONFIG_TYPHOON) += typhoon.o` builds the 3CR990 Typhoon driver.

## Control Flow

- Kbuild evaluates each `obj-$()` expression using the corresponding Kconfig symbol.
- Built-in `y` symbols add objects to the built-in kernel link; module `m` symbols create loadable modules; disabled symbols add nothing.
- There is no local composite object or subdirectory recursion in this file.

## Dependencies

- Depends on `sources/linux/drivers/net/ethernet/3com/Kconfig` to define `CONFIG_EL3`, `CONFIG_VORTEX`, and `CONFIG_TYPHOON`.
- Depends on the source files `3c509.c`, `3c59x.c`, and `typhoon.c` being present in this directory.
- Uses standard Linux Kbuild `obj-*` semantics.

## Integration Points

- The parent Ethernet Makefile includes this vendor directory when the Linux networking tree is built.
- Module names follow object names, so users see modules named `3c509`, `3c59x`, and `typhoon`.
- The driver sources provide their own module metadata and init/exit routines.

## Risks

- If an object is listed under the wrong symbol, enabling a Kconfig option would build the wrong driver or omit the intended one.
- This file has no dependency declarations of its own, so Kconfig must remain authoritative for bus/helper requirements.
- Renaming driver files or module names requires coordinated updates here and in Kconfig help text.

## Test/Build Signals

- Build signal: `CONFIG_VORTEX=m` should produce `3c59x.ko`; `CONFIG_TYPHOON=m` should produce `typhoon.ko`; `CONFIG_EL3=m` should produce `3c509.ko`.
- Negative build signal: setting the symbols to `n` should leave the corresponding objects out of the build.
