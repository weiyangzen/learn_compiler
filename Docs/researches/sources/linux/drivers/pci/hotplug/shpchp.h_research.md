# Research: sources/linux/drivers/pci/hotplug/shpchp.h

## Purpose
This header defines the shared structures, constants, register layout, logging helpers, and internal APIs for the Standard Hot Plug Controller PCI driver.

## Important APIs and Data Structures
`struct slot` stores per-slot state, saved LED/presence/latch/power values, workqueue, delayed button work, mutex, and hotplug core object. `struct controller` stores controller locks, slot list, PCI bridge, MMIO register mapping, SHPC capability metadata, and poll timer. `struct ctrl_reg` and `enum ctrl_offsets` model the SHPC working register set. The header declares controller, policy, hardware, PCI enumeration, and sysfs helper functions.

## Control Flow
The header has inline helpers for slot name lookup, `hotplug_slot` conversion, slot lookup by device number, and AMD POGO erratum save/restore. The erratum helpers mask and restore PCI-X error reporting registers around slot enable.

## Dependencies
It depends on PCI core types, PCI hotplug core, delayed work, mutexes, timers, and SHPC implementation files. Register constants are consumed heavily by `shpchp_hpc.c`, while state constants are consumed by `shpchp_ctrl.c`.

## Integration Points
All SHPC source files include this header. It forms the private contract between PCI driver probing, hardware register access, interrupt/event policy, device enumeration, and the controller sysfs diagnostic file.

## Risks
The packed register structure must match the SHPC specification offsets. Inline AMD erratum code directly manipulates bridge config registers and must remain restricted to matching hardware. Saved status values are used as fallbacks when hardware reads fail, so state can become stale if updates are missed.

## Test and Build Signals
Build signals include successful compilation of all `shpchp_*` files. Runtime signals include valid slot registration, correct controller MMIO access, and absence of erratum side effects on non-AMD POGO devices.
