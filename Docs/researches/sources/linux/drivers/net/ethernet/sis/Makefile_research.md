# Research: sources/linux/drivers/net/ethernet/sis/Makefile

## Purpose
This Makefile maps SiS Ethernet Kconfig symbols to driver objects.

## Important APIs/Data Structures
The build rules are `obj-$(CONFIG_SIS190) += sis190.o` and `obj-$(CONFIG_SIS900) += sis900.o`.

## Control Flow
Kbuild compiles each object independently when its matching Kconfig symbol is enabled. There is no additional build-time logic in this file.

## Dependencies
It depends on `CONFIG_SIS190` and `CONFIG_SIS900` from `sis/Kconfig` and on the corresponding source files elsewhere in the directory.

## Integration Points
The objects built by this Makefile provide the actual PCI netdevice drivers for SiS190/SiS191 and SiS900/7016 hardware.

## Risks
Because this file contains only direct object mappings, it cannot compensate for missing Kconfig dependencies or source-level conditional requirements.

## Test/Build Signals
Expected build signals are `sis190.o` included when `CONFIG_SIS190` is enabled and `sis900.o` included when `CONFIG_SIS900` is enabled, including module outputs for `m` configurations.
