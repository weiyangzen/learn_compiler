# Research: sources/linux/drivers/net/ethernet/pensando/Makefile

## Purpose
This vendor-level Makefile connects the Pensando Ethernet directory to the Ionic driver subdirectory when `CONFIG_IONIC` is enabled.

## Important APIs/Data Structures
The only build rule is `obj-$(CONFIG_IONIC) += ionic/`, which tells kbuild to descend into `sources/linux/drivers/net/ethernet/pensando/ionic/` for built-in or module builds.

## Control Flow
Kbuild evaluates `CONFIG_IONIC`; if it is `y` or `m`, the `ionic/` child Makefile is processed. If it is unset, no Pensando Ethernet objects are built from this directory.

## Dependencies
This file depends on the Kconfig symbol defined in the sibling `Kconfig`. It has no direct C dependencies, but it controls whether the more detailed Ionic object list is visible to kbuild.

## Integration Points
It is reached from the broader Ethernet driver Makefile hierarchy. Its child Makefile produces the `ionic` module or built-in object collection.

## Risks
Because this file only gates subdirectory traversal, any symbol mismatch with Kconfig would silently omit the whole Ionic driver. Additional Pensando drivers would need separate rules here rather than being appended to the Ionic object list.

## Test/Build Signals
With `CONFIG_IONIC=m`, kbuild should descend into `ionic/` and produce `ionic.ko`. With `CONFIG_IONIC=y`, Ionic objects should link into vmlinux. With `CONFIG_IONIC=n`, this Makefile should contribute no objects.
