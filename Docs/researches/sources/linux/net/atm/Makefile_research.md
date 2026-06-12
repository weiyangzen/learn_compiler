# Research: sources/linux/net/atm/Makefile

## Purpose
`net/atm/Makefile` defines the ATM protocol family build composition.

## Important APIs and Data Structures
The composite `atm-y` object includes `addr.o`, `pvc.o`, `signaling.o`, `svc.o`, `ioctl.o`, `common.o`, `atm_misc.o`, `raw.o`, `resources.o`, and `atm_sysfs.o`. `atm-$(CONFIG_PROC_FS)` adds `proc.o`.

Top-level objects are `obj-$(CONFIG_ATM) += atm.o`, `obj-$(CONFIG_ATM_BR2684) += br2684.o`, and `obj-$(CONFIG_PPPOATM) += pppoatm.o`.

## Control Flow
Kbuild composes `atm.o` from the listed core objects when `CONFIG_ATM` is enabled. Optional proc support and extension modules are built depending on their symbols.

## Dependencies
The file depends on `CONFIG_ATM`, `CONFIG_ATM_BR2684`, `CONFIG_PROC_FS`, and `CONFIG_PPPOATM`, as resolved by Kconfig files in and outside this directory.

## Integration Points
This Makefile links the local files in this work item into the ATM core (`addr.c`, `atm_misc.c`, `atm_sysfs.c`) and the separate RFC2684 module (`br2684.c`). The core object provides services consumed by drivers and protocol backends.

## Risks
Missing objects in `atm-y` would cause link failures or incomplete ATM core behavior. Optional proc and backend objects must align with source-level `#ifdef` usage.

## Test and Build Signals
Build signals are successful `atm.o`, `br2684.o`, and `pppoatm.o` builds under their respective configs, plus no unresolved symbols when procfs is disabled.
