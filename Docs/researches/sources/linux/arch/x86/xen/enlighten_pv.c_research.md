# Research: sources/linux/arch/x86/xen/enlighten_pv.c

## Purpose
Implements the core x86 Xen PV guest paravirtualization layer. This file installs the PV `pv_ops` backend, rewrites descriptor/trap handling for Xen, adapts privileged CPU operations to hypercalls, initializes PV boot state, and coordinates PV SMP/timer/console/firmware setup.

## Important APIs/Data Structures
- Per-CPU state for lazy hypercall/MMU modes, shadow TLS descriptors, and cached CR0 values.
- PV replacements for CPU operations: `xen_cpuid()`, MSR accessors, debug register accessors, `xen_load_gdt()`, `xen_load_idt()`, `xen_set_ldt()`, and segment base writers.
- Xen-specific trap conversion infrastructure: `trap_array`, `get_trap_addr()`, `cvt_gate_to_trap()`, and `xen_copy_trap_info()`.
- `xen_start_kernel(struct start_info *si)`: first C function in Xen PV boot.
- `x86_hyper_xen_pv`: hypervisor descriptor for PV detection.

## Control Flow
PV boot begins in `xen_start_kernel()`. It clears BSS, stores `xen_start_info`, selects the PV hypercall entry, installs the Xen PV `pv_ops` table, initializes IRQ and MMU subsystems, builds the PFN->MFN map, configures GDT/IDT/traps, sets up APIC and SMP, remaps the kernel page tables, populates `boot_params`, initializes Dom0- or DomU-specific firmware/console/PCI behavior, and finally jumps into normal x86 startup. After boot, the file continues to serve as the CPU/paravirt backend for descriptor updates, trap table synchronization, MSR emulation, context switching, and CPU hotplug preparation.

## Dependencies
- Broadest dependency surface in this subset: Xen hypercalls and interfaces, x86 descriptor/trap infrastructure, MMU helpers, APIC, console, ACPI, PCI, PMU, and boot parameter code.
- Strongly coupled with `mmu_pv.c`, `apic.c`, `irq.c`, `multicalls.c`, and shared helpers from `enlighten.c`.

## Integration Points
- Owns the Xen PV `pv_ops` installation for CPU and IRQ behavior.
- Uses multicall batching for descriptor/MMU-related updates.
- Calls into Xen APIC/MMU/time/SMP subsystems during boot.
- Supplies firmware-derived data such as EDD and keyboard flags to generic kernel boot structures.

## Risks
- This is extremely sequencing-sensitive early boot code and intentionally disables stack protector at build time.
- Descriptor/trap translation must match Xen expectations exactly; mistakes can break exception delivery or privilege boundaries.
- The file contains many `BUG`, `panic`, and unconditional hypercall assumptions, showing low tolerance for partial failure once PV boot commits.

## Test/Build Signals
- Built only with `CONFIG_XEN_PV`.
- Uses `early_param("xen_msr_safe", ...)`, exported per-CPU state, and the `x86_hyper_xen_pv` registration as major integration points.
- Successful PV guest boot is the main end-to-end test, and CPU hotplug/SMP, trap handling, and reboot paths exercise large portions of this file.
