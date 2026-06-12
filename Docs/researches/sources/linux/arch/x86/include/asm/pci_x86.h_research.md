# Research: sources/linux/arch/x86/include/asm/pci_x86.h

## Purpose
Collects the low-level x86 PCI probing flags, raw access interfaces, legacy IRQ-routing structures, and MMCONFIG region management declarations used by the architecture PCI implementation.

## Important APIs/Data Structures
- Probe-policy flags such as `PCI_PROBE_CONF1`, `PCI_PROBE_MMCONF`, `PCI_USE__CRS`, and `PCI_NOASSIGN_BARS` describe how x86 PCI initialization should behave on a given platform.
- `struct irq_info`, `struct irq_routing_table`, and `struct irt_routing_table` encode the packed BIOS-era IRQ routing tables that x86 still knows how to parse.
- `struct pci_raw_ops` plus `raw_pci_ops`, `raw_pci_ext_ops`, `pci_mmcfg`, and `pci_direct_conf1` define the raw configuration-access backends the rest of arch PCI code can select from.
- `struct pci_mmcfg_region` and the `pci_mmconfig_*` declarations cover ECAM/MMCONFIG discovery, insertion, lookup, map/unmap, and lifetime management.
- The `mmio_config_read*()` and `mmio_config_write*()` helpers intentionally force AMD Family 10h MMCONFIG accesses through `%eax/%ax/%al` as documented by the BKDG.

## Control Flow
Initialization code outside this header decides which probe flags are active and which `pci_raw_ops` backend to install. Once selected, callers route reads and writes through the backend tables, while MMCONFIG helpers manage region discovery and mapping lifecycle. The inline MMIO helpers are single-instruction accessors with constrained registers for hardware compatibility.

## Dependencies
- Includes: `<linux/errno.h>`, `<linux/init.h>`, `<linux/ioport.h>`, `<linux/spinlock.h>`.
- Configuration gates visible in this header: `CONFIG_PCI_DIRECT`, `CONFIG_PCI_BIOS`, `CONFIG_PCI`, `CONFIG_ACPI`.
- Externally supplied state or entry points referenced directly: `extern unsigned int pci_probe`, `extern unsigned long pirq_table_addr`, `extern int pcibios_last_bus`, `extern struct pci_ops pci_root_ops`, `extern unsigned int pcibios_irq_mask`, `extern raw_spinlock_t pci_config_lock`.
- Named types declared locally include `enum pci_bf_sort_state`, `struct pci_dev`, `struct irq_info`, `struct irq_routing_table`, `struct irq_info`, `struct irt_routing_table`, `struct irq_info`, `struct pci_raw_ops`, ....
- Callable surface visible from this header includes `pcibios_resource_survey`, `pcibios_set_cache_line_size`, `pcibios_scan_specific_bus`, `int`, `void`, `mp_should_keep_irq`, `pci_direct_probe`, `pci_direct_init`, `pci_pcbios_init`, `dmi_check_pciprobe`, ....

## Integration Points
- Sits under all x86 PCI initialization: BIOS probing, direct port access, ECAM/MMCONFIG, IRQ routing, and DMI-based probe policy adjustments.
- Consumed by `pci-pc.c`, `pci-irq.c`, `pci-mmconfig.c`, and other arch PCI sources called out in the comments.

## Risks
- This file mixes ABI structures, policy bits, and raw hardware access; small mistakes can misdetect buses, corrupt MMCONFIG access, or route interrupts incorrectly.
- The AMD register-constraint helpers are there for a reason: 'cleaning them up' into normal pointer dereferences can violate hardware requirements.

## Test/Build Signals
- Coverage should include systems with ECAM/MMCONFIG, direct config-space access, ACPI `_CRS`, and legacy IRQ routing tables.
- Runtime breakage often appears as missing PCI devices, bad config-space reads, or unrouteable interrupts long before higher-level drivers load.
- This header contains inline assembly or alternatives machinery, so objtool/assembler coverage matters in addition to C compilation.
