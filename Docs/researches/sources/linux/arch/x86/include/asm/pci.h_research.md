# Research: sources/linux/arch/x86/include/asm/pci.h

## Purpose
Defines the x86 arch-private PCI bus metadata and the inline helpers that connect generic PCI code to x86 NUMA, MSI, VMD, and legacy routing behavior.

## Important APIs/Data Structures
- `struct pci_sysdata` is the key payload: it carries domain, NUMA node, optional ACPI companion, optional IOMMU data, optional MSI fwnode, and optional Intel VMD parentage.
- `pci_domain_nr()`, `pci_proc_domain()`, `_pci_root_bus_fwnode()`, and `is_vmd()` are the public inline accessors generic PCI code uses to query x86-specific state.
- `pcibios_assign_all_busses()`, `pci_legacy_init()`, `pcibios_scan_root()`, and IRQ-routing helpers declare the major arch entry points into x86 PCI setup.
- `cpumask_of_pcibus()` ties a bus back to NUMA locality so IRQ and DMA policy can stay topology-aware.

## Control Flow
Most flow is configuration-gated inline access. Depending on build options, helpers collapse to direct field lookups or stubs; runtime PCI setup then calls the declared `pcibios_*` entry points to scan roots, allocate IOMMU state, and process early quirks.

## Dependencies
- Includes: `<linux/mm.h> /* for struct page */`, `<linux/types.h>`, `<linux/slab.h>`, `<linux/string.h>`, `<linux/scatterlist.h>`, `<linux/numa.h>`, `<asm/io.h>`, `<asm/memtype.h>`.
- Configuration gates visible in this header: `CONFIG_ACPI`, `CONFIG_X86_64`, `CONFIG_PCI_MSI`, `CONFIG_VMD`, `CONFIG_PCI`, `CONFIG_PCI_DOMAINS`, `CONFIG_NUMA`.
- Externally supplied state or entry points referenced directly: `extern int pci_routeirq`, `extern int noioapicquirk`, `extern int noioapicreroute`, `extern unsigned int pcibios_assign_all_busses(void)`, `extern int pci_legacy_init(void)`, `extern unsigned long pci_mem_start`.
- Named types declared locally include `struct pci_sysdata`, `struct acpi_device`, `struct pci_dev`, `struct irq_routing_table`.
- Callable surface visible from this header includes `pci_domain_nr`, `pcibios_assign_all_busses`, `pci_legacy_init`, `pcibios_scan_root`, `pcibios_set_irq_routing`, `pci_dev_has_default_msi_parent_domain`, `early_quirks`, `pci_iommu_alloc`, `cpumask_of_node`.

## Integration Points
- Bridges generic `struct pci_bus` handling to x86-specific domain numbering, NUMA affinity, MSI parent domains, and legacy BIOS/ACPI initialization paths.
- Touches memory-type policy through `arch_can_pci_mmap_wc()` and PAT support.

## Risks
- The `sysdata` contract is shared between generic PCI code and x86 enumeration, so field layout or semantic changes can break domain numbering, MSI setup, or NUMA placement.
- Fallback stubs look harmless but can hide missing feature wiring if a configuration unexpectedly disables a required path.

## Test/Build Signals
- Coverage should include PCI domains, MSI, NUMA, VMD, and both ACPI and legacy initialization paths.
- Failures show up as wrong bus domains, missing MSI parents, or root buses assigned to the wrong NUMA node.
