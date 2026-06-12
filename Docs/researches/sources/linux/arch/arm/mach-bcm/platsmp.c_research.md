# Research: sources/linux/arch/arm/mach-bcm/platsmp.c

## Purpose
This source file implements SMP and CPU lifecycle support for `mach-bcm`, including secondary CPU release, power sequencing, or hotplug behavior.

## Important APIs/Data Structures
Primary routines: `scu_a9_enable`, `secondary_boot_addr_for`, `nsp_write_lut`, `bcm_smp_prepare_cpus`, `kona_boot_secondary`, `bcm23550_boot_secondary`, `nsp_boot_secondary`, `bcm2836_boot_secondary`.
Named data structures: `device_node`.
Notable constants/macros: `CORTEX_A9_SCU_SIZE`, `SECONDARY_TIMEOUT_NS`, `BOOT_ADDR_CPUID_MASK`, `OF_SECONDARY_BOOT`, `MPIDR_CPUID_BITMASK`, `CDC_CMD`, `CDC_CMD_OFFSET`, `CDC_CMD_REG`.

## Control Flow
The main path prepares shared CPU state, writes a boot vector or power-control registers, issues a wake/reset event, and waits for a secondary core handshake. Hotplug paths mirror this with cache flushes, WFI, and power-state polling.

## Dependencies
Direct code dependencies: `linux/cpumask.h`, `linux/delay.h`, `linux/errno.h`, `linux/init.h`, `linux/io.h`, `linux/irqchip/irq-bcm2836.h`, `linux/jiffies.h`, `linux/of.h`, `linux/of_address.h`, `linux/sched.h`, `linux/sched/clock.h`, `linux/smp.h`, and 5 more..
The file also depends on generic ARM machine infrastructure and sibling `mach-bcm` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `scu_a9_enable`, `secondary_boot_addr_for`, `nsp_write_lut`, `bcm_smp_prepare_cpus`, `kona_boot_secondary`, `bcm23550_boot_secondary`, `nsp_boot_secondary`, `bcm2836_boot_secondary` when those symbols are referenced from other files or callback tables.
Device-tree integration is explicit through OF helpers, device-node lookups, or compatible-table declarations.
Interrupt integration reaches Linux irqchip/irqdomain layers rather than standalone board code.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.
- CPU bring-up and hotplug code is race-prone because it depends on barriers, cache coherency, boot vectors, and timeout-based handshakes across cores.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
Runtime signal: SMP validation requires booting with multiple CPUs online and, where applicable, exercising CPU hotplug paths.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
