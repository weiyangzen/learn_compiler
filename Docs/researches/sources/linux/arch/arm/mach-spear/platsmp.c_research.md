# Research: sources/linux/arch/arm/mach-spear/platsmp.c

## Purpose
This file implements SPEAr13xx SMP bring-up using a holding-pen model and SCU enablement. It publishes the secondary startup address into system SRAM, releases CPUs by writing a synchronized pen variable, and exposes the family SMP operations object.

## Important APIs/Data Structures
Important state includes the global `volatile int spear_pen_release`, the `boot_lock`, and the fixed `scu_base`. Key functions are `spear_write_pen_release()`, `spear13xx_secondary_init()`, `spear13xx_boot_secondary()`, `spear13xx_smp_init_cpus()`, and `spear13xx_smp_prepare_cpus()`, grouped into `spear13xx_smp_ops`.

## Control Flow
Preparation enables the SCU and writes the physical address of `spear13xx_secondary_startup` into `SYS_LOCATION` so the boot monitor knows where to jump. Booting a secondary locks `boot_lock`, publishes the target hardware CPU ID into `spear_pen_release`, spins until the secondary resets the variable to `-1`, and then releases the lock so the secondary can continue. The secondary init path clears the release variable and synchronizes with the primary through the same lock.

## Dependencies
It depends on the assembly holding-pen entry in `headsmp.S`, ARM SCU support, the SRAM `SYS_LOCATION` mapping from `spear.h`, and cache synchronization helpers to make `spear_pen_release` visible outside coherency. Hotplug support hooks into `hotplug.c`.

## Integration Points
This file is the central SMP backend for SPEAr13xx machine descriptors such as `spear1310.c` and `spear1340.c`. It also defines the global pen variable used by both startup and hotplug code.

## Risks
The code comments explicitly warn that the pen-release logic is delicate. Failures in visibility or locking can leave secondaries spinning forever or produce rare races during bring-up and hotplug.

## Test/Build Signals
Build signals include successful linkage with SCU support, holding-pen assembly, and optional hotplug code. Runtime confirmation is clean multicore bring-up and correct synchronization between primary and secondary CPUs.
