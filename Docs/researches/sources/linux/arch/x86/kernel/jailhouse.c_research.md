# Research: sources/linux/arch/x86/kernel/jailhouse.c

## Purpose
This file provides the x86 hypervisor backend for Jailhouse non-root cells. It detects the hypervisor, parses Jailhouse-specific setup data from boot parameters, replaces early x86 init hooks with paravirtual implementations, and configures interrupt, timer, PCI, and legacy-device behavior suitable for a constrained cell environment.

## Important APIs/data structures
- `struct jailhouse_setup_data setup_data`: copied from boot setup-data and used throughout init.
- `jailhouse_cpuid_base()` / `jailhouse_detect()`: identify Jailhouse through hypervisor CPUID leaves.
- `jailhouse_init_platform()`: central init hook that rewires `x86_init`, `x86_platform`, `legacy_pic`, and reboot behavior.
- `jailhouse_parse_smp_config()`: synthesizes LAPIC/IOAPIC/SMP configuration from Jailhouse setup data.
- `jailhouse_pci_arch_init()`: forces direct PCI scanning and optional MMCONFIG setup.
- `jailhouse_serial_fixup()` / `jailhouse_serial_workaround()`: selectively expose legacy UARTs based on setup-data flags.
- `x86_hyper_jailhouse`: exported hypervisor descriptor used by generic x86 hypervisor selection.

## Control flow
Detection starts with `jailhouse_detect()`, which checks CPUID support and the Jailhouse signature. During platform init, `jailhouse_init_platform()` overrides early IRQ, timer, mptable, and PCI hooks, points calibration/wallclock handlers at Jailhouse-specific implementations, disables unsupported legacy features, and scans the boot setup-data chain until it finds `SETUP_JAILHOUSE`. It validates version/compatibility, seeds timer and PM timer information, disables ACPI, and optionally configures serial filtering. Later boot stages use `jailhouse_parse_smp_config()` to register LAPIC IDs, optional IOAPIC state, and legacy UART IRQ mappings. Restart requests are redirected to `machine_halt()` because non-root cells cannot reboot the machine.

## Dependencies
- Hypervisor detection helpers such as `cpuid_base_hypervisor()`.
- Early memory mapping via `early_memremap()` / `early_memunmap()`.
- x86 boot/init interfaces: `x86_init`, `x86_platform`, `machine_ops`, `legacy_pic`.
- MP/IOAPIC registration helpers such as `topology_register_apic()`, `mp_register_ioapic()`, `mp_save_irq()`.
- Optional PCI MMCONFIG support and serial8250 configurator hooks.

## Integration points
- Integrated through `const struct hypervisor_x86 x86_hyper_jailhouse`.
- Supplies synthetic SMP topology to the generic MP parsing layer.
- Supplies paravirtual calibration and wallclock stubs to x86 platform code.
- Coordinates with `serial8250` and PCI discovery to expose only cell-owned resources.

## Risks
- Missing or malformed setup data leads to early `panic()`, which is intentional but makes boot highly dependent on the bootloader/hypervisor contract.
- Version checks are strict; incompatible Jailhouse revisions fail hard instead of degrading gracefully.
- ACPI is globally disabled for the cell, so any hidden dependency on ACPI tables would break later subsystems.
- UART filtering can silently zero `iobase` for inaccessible ports, which changes device visibility rather than returning explicit errors.

## Test/build signals
- Boot-time logs should show PM timer, UART enablement, and Jailhouse-specific initialization paths.
- Successful detection should select `x86_hyper_jailhouse`.
- SMP and IOAPIC bring-up in a non-root cell is the main runtime validation path.
- Serial behavior differs between setup-data version 1 and version 2+, which is a useful compatibility signal.
