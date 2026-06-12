# Research: sources/linux/arch/powerpc/sysdev/xics/icp-native.c

## Purpose
Implements the native MMIO-backed XICS Interrupt Presentation Controller backend, including KVM-latched interrupt handling and offline-CPU interrupt flushing.

## Important APIs/Data Structures
The main API is `icp_native_init()`, which selects the static `icp_native_ops`. Important helpers are `icp_native_get_irq()`, `icp_native_eoi()`, `icp_native_set_cpu_priority()`, `icp_native_cause_ipi()`, `icp_native_flush_interrupt()`, and `xics_wake_cpu()`. Core data is the per-CPU MMIO mapping array `icp_native_regs[]` and the register layout `struct icp_ipl`.

## Control Flow
Initialization walks DT nodes describing interrupt-presentation blocks, maps each CPU's MMIO window, and records it by Linux CPU ID. Runtime IRQ fetch first checks for a KVM-latched XICS interrupt, then reads XIRR from the current CPU's MMIO block, filters spurious vectors, and maps valid vectors through `xics_host`. EOI restores the saved CPPR and writes back the vector. On SMP systems, IPIs are delivered by setting MFRR/QIRR state and are consumed by `icp_native_ipi_action()`, which clears the pending host IPI state before calling `smp_ipi_demux()`.

## Dependencies
Depends on OF address parsing, MMIO reservation/mapping, KVM PowerPC hooks, doorbell/IPI support, and the shared XICS core.

## Integration Points
This file is the bare-metal presentation-controller backend used by `xics-common.c` when no hypervisor or OPAL backend is selected.

## Risks
CPU-to-hardware-server matching is explicitly acknowledged as a fragile assumption. Mapping failures or inconsistent DT server ranges can leave some CPUs without ICP windows. Like other XICS backends, it relies on the common ICS path to disable unknown interrupts.

## Test/Build Signals
There are no self-tests. Runtime signs include successful MMIO reservation/mapping for online CPUs and correct interrupt/IPI behavior on native XICS hardware.
