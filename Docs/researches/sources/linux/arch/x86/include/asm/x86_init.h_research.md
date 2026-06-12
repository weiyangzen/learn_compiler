# Research: sources/linux/arch/x86/include/asm/x86_init.h

## Purpose
Defines the central x86 platform-ops contract used during early boot and runtime customization. The header packages architecture hooks for resource discovery, SMP table parsing, IRQ setup, paging, timers, IOMMU, PCI, hypervisor setup, ACPI, guest memory-encryption helpers, and runtime platform services.

## Important APIs/Data Structures
`struct x86_init_ops`, `struct x86_cpuinit_ops`, `struct x86_platform_ops`, `struct x86_hyper_runtime`, `struct x86_guest`, `struct x86_apic_ops`, and the exported globals `x86_init`, `x86_cpuinit`, `x86_platform`, `x86_msi`, `x86_apic_ops`. Notable callbacks include `memory_setup`, `pagetable_init`, `create_pci_msi_domain`, `set_root_pointer/get_root_pointer`, and guest encryption transition helpers.

## Control Flow
There is no executable logic beyond no-op declarations; the file’s control flow is inversion-of-control. Early boot code fills or overrides these function tables, then generic x86 initialization calls through them in a staged order: memory/resource discovery, interrupt topology, paging, timers, bus setup, ACPI, and runtime services. Runtime consumers later use `x86_platform` and `x86_hyper_runtime` for clock, NMI, real-mode trampoline, APIC, and confidential-guest operations.

## Dependencies
Forward-declares `ghcb`, MP table types, `pt_regs`, `cpuinfo_x86`, `irq_domain`, and `timespec64`. It depends on the rest of arch/x86 to provide concrete implementations and populate the global ops structures.

## Integration Points
Acts as the architectural seam between generic x86 boot/runtime code and platform-specific or hypervisor-specific backends. It integrates ACPI root-pointer handling, MSI/APIC setup, paravirtualized x2APIC/MSI capabilities, hotplug clockevent setup, and CoCo guest encryption policy into a single callout surface.

## Risks
Incorrect callback population can break boot ordering, mis-detect legacy hardware, skip resource reservations, or corrupt interrupt routing. The guest encryption hooks are high risk because wrong TLB/cache/visibility behavior can cause memory corruption or confidential-computing exposure.

## Test/Build Signals
Build signal is structural: this header is consumed by core x86 init objects referenced from `arch/x86/kernel/Makefile`. Test signal comes from successful boot across bare metal, hypervisors, and confidential-guest configurations; failures typically appear as early-boot hangs, bad IRQ routing, or broken ACPI/resource discovery.
