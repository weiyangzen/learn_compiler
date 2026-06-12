# Research: sources/linux/arch/arm/mach-berlin/platsmp.c

## Purpose
This source file implements SMP and CPU lifecycle support for `mach-berlin`, including secondary CPU release, power sequencing, or hotplug behavior.

## Important APIs/Data Structures
Primary routines: `berlin_perform_reset_cpu`, `berlin_boot_secondary`, `berlin_smp_prepare_cpus`, `berlin_cpu_die`, `berlin_cpu_kill`.
Named data structures: `device_node`.
Notable constants/macros: `CPU_RESET_SC`, `CPU_RESET_NON_SC`, `RESET_VECT`, `SW_RESET_ADDR`.

## Control Flow
The main path prepares shared CPU state, writes a boot vector or power-control registers, issues a wake/reset event, and waits for a secondary core handshake. Hotplug paths mirror this with cache flushes, WFI, and power-state polling.

## Dependencies
Direct code dependencies: `linux/io.h`, `linux/delay.h`, `linux/of.h`, `linux/of_address.h`, `asm/cacheflush.h`, `asm/cp15.h`, `asm/page.h`, `asm/smp_plat.h`, `asm/smp_scu.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-berlin` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `berlin_perform_reset_cpu`, `berlin_boot_secondary`, `berlin_smp_prepare_cpus`, `berlin_cpu_die`, `berlin_cpu_kill` when those symbols are referenced from other files or callback tables.
Device-tree integration is explicit through OF helpers, device-node lookups, or compatible-table declarations.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.
- CPU bring-up and hotplug code is race-prone because it depends on barriers, cache coherency, boot vectors, and timeout-based handshakes across cores.

## Test/Build Signals
Runtime signal: SMP validation requires booting with multiple CPUs online and, where applicable, exercising CPU hotplug paths.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
