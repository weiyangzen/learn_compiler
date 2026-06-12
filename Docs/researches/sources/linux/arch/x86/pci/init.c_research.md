# Research: sources/linux/arch/x86/pci/init.c

## Purpose
`init.c` is the x86 PCI bootstrap coordinator. It orders the architecture-specific probe stages so early ECAM discovery, platform overrides, PCI BIOS fallback, direct configuration probing, and MSI domain setup happen in a controlled sequence.

## Important APIs/data structures
- `pci_arch_init()`: single `arch_initcall()` entrypoint.
- `pci_probe`: global probe-mode bitmask that gates MMCONFIG and direct probing.
- `x86_init.pci.arch_init`: platform hook for Xen, Intel MID, CE4100, and other x86 variants.
- `x86_create_pci_msi_domain()`: creates the MSI irqdomain after platform PCI hooks have had a chance to replace it.

## Control flow
The function probes direct config-space access first with `pci_direct_probe()`, optionally runs `pci_mmcfg_early_init()`, invokes the platform `x86_init.pci.arch_init()` hook, then creates the PCI MSI domain. If the platform hook indicates that classic PCI BIOS probing should continue, it runs `pci_pcbios_init()`, follows with `pci_direct_init(type)`, validates that at least one raw config accessor exists, and finally applies DMI probe/alignment quirks.

## Dependencies
It depends on `<asm/pci_x86.h>` for raw PCI infrastructure, `<asm/x86_init.h>` for platform callbacks, and `<asm/irqdomain.h>` for MSI domain creation. It also relies on the PCI BIOS and MMCONFIG helpers implemented in sibling files.

## Integration points
This file is the handoff between early x86 boot and the generic PCI core. Every later x86 PCI path is downstream of the ordering decisions made here.

## Risks
The main risk is ordering sensitivity. If MSI-domain creation moved earlier, Xen-style overrides would be missed; if BIOS fallback moved later, peer-bus discovery that depends on `pcibios_last_bus` could break.

## Test/build signals
Build signal is the `arch_initcall(pci_arch_init)` registration. Runtime signals are the fatal log when no config accessor is found and the presence or absence of MMCONFIG/direct/BIOS probe logs during boot.
