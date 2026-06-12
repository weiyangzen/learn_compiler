# Research: sources/linux/drivers/net/fddi/Makefile

## Purpose
This Makefile maps FDDI Kconfig symbols to the corresponding driver objects and subdirectory build.

## Important APIs and Data Structures
- `obj-$(CONFIG_DEFXX) += defxx.o` builds the Digital DEFTA/DEFEA/DEFPA driver.
- `obj-$(CONFIG_DEFZA) += defza.o` builds the DEC DEFZA TURBOchannel driver.
- `obj-$(CONFIG_SKFP) += skfp/` descends into the SysKonnect FDDI driver subtree.

## Control Flow
Kbuild evaluates each FDDI driver symbol independently. A value of `y` links the object or subdirectory built-in, `m` builds it as module output where supported, and unset omits it. The `skfp/` entry delegates further build details to that subdirectory.

## Dependencies
The Makefile relies on `drivers/net/fddi/Kconfig` to define `CONFIG_DEFXX`, `CONFIG_DEFZA`, and `CONFIG_SKFP`, and on the corresponding source files or subdirectory being present. Bus and helper dependencies are handled in Kconfig.

## Integration Points
This file is included by the parent network driver build. It connects top-level FDDI selections to the concrete object names used by module loading and built-in linkage.

## Risks
The logic is direct, but object-name drift or symbol renames would break builds. Because `skfp/` is a subdirectory rather than a single object, changes there can affect build recursion and module composition outside this file.

## Test and Build Signals
Build tests should verify each selected symbol produces the expected object or subdirectory output. The important signal is that `CONFIG_DEFXX`, `CONFIG_DEFZA`, and `CONFIG_SKFP` independently control their build products without pulling unrelated FDDI drivers.
