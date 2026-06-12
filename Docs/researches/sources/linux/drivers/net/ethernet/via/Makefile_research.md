# Research: sources/linux/drivers/net/ethernet/via/Makefile

## Purpose
This Makefile connects VIA Ethernet Kconfig symbols to their driver object files.

## Important APIs/Data Structures
It uses standard kbuild object selection: `obj-$(CONFIG_VIA_RHINE) += via-rhine.o` and `obj-$(CONFIG_VIA_VELOCITY) += via-velocity.o`.

## Control Flow
There is no runtime control flow. At build time, enabled or modular symbols determine whether the Rhine and Velocity source files are compiled and linked.

## Dependencies
The Makefile depends on `CONFIG_VIA_RHINE` and `CONFIG_VIA_VELOCITY` from the adjacent Kconfig. Source-level dependencies are managed by each C file and by the selected helper symbols in Kconfig.

## Integration Points
The file integrates the VIA directory into the kernel Ethernet driver build. It is the only build mapping for `via-rhine.c` and `via-velocity.c`.

## Risks
The rules are one-object mappings, so renaming either C file or adding split helper objects requires updating this file. Otherwise the risk surface is low.

## Test/Build Signals
When `CONFIG_VIA_RHINE` is enabled, kbuild should compile `via-rhine.o`; when `CONFIG_VIA_VELOCITY` is enabled, it should compile `via-velocity.o`. Module builds should produce the modules named in Kconfig help: `via-rhine` and `via-velocity`.
