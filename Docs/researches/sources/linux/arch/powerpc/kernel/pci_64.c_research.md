# Research: sources/linux/arch/powerpc/kernel/pci_64.c

## Purpose
This file is the PPC64 PCI initialization frontend. It always enables PCI domains, maps/unmaps PHB I/O windows into the kernel virtual address space, exposes PPC64-specific `pciconfig_iobase` behavior, and supplies NUMA/OF helpers used by the rest of the PCI stack.

## Important APIs/Data Structures
- Global `pci_io_base`: lowest virtual I/O base used for BAR-relative I/O assumptions.
- `pcibios_init()`: PPC64 PCI init entrypoint.
- I/O mapping helpers:
  - `ioremap_phb()`
  - `pcibios_map_phb_io_space()`
  - `pcibios_map_io_space()`
  - `pcibios_unmap_io_space()`
  - `pcibios_setup_phb_io_space()`
- `SYSCALL_DEFINE3(pciconfig_iobase, ...)`: PPC64 user ABI for querying bridge/I/O bases.
- `pcibus_to_node()`: returns PHB NUMA node.
- `pci_device_from_OF_node()` on pmac: directly pulls bus/devfn from `PCI_DN`.

## Control Flow
- `pcibios_init()` sets `ppc_md.phys_mem_access_prot` to the PCI-aware implementation, forces `/proc` PCI domains on PPC64, scans each PHB in `hose_list`, runs common resource survey, adds devices, and finally executes `ppc_md.pcibios_fixup()`.
- `pcibios_map_phb_io_space()` aligns the PHB physical I/O aperture to page boundaries, allocates a vmalloc-style area in the PHB I/O region, maps it uncached, computes `io_base_virt`, and offsets the PHB I/O resource so generic code sees the final virtual-space-based range.
- `pcibios_map_io_space()` is a wrapper:
  - for subordinate P2P buses, it only logs because the page tables already exist
  - for root buses, it maps the PHB aperture.
- `pcibios_unmap_io_space()` reverses that logic:
  - for P2P bridges, it flushes hash translations over the affected window on Book3S/64
  - for PHBs, it `iounmap()`s the allocated I/O mapping.
- `pciconfig_iobase` finds the root bus whose bus-number resource covers `in_bus`, applies a MacRISC4 AGP compatibility hack for bus 0, derives the PHB through `PCI_DN(hose_node)->phb`, and returns bridge/I/O metadata.

## Dependencies
- Common PCI backend from `pci-common.c`: `hose_list`, `pcibios_scan_phb()`, `pcibios_resource_survey()`, `pci_phys_mem_access_prot()`.
- PPC64 virtual memory primitives: `__get_vm_area_caller()`, `ioremap_page_range()`, `vunmap_range()`, `iounmap()`.
- Hash MMU specific support on Book3S/64: `__flush_hash_table_range()`.
- OF helpers and PowerPC machine compatibility checks.

## Integration Points
- Supplies the PPC64 implementation of PHB I/O-space mapping used by the common PHB scanner.
- Connects PCI MMIO mapping behavior to `/dev/mem` policy by overriding `ppc_md.phys_mem_access_prot`.
- Exposes NUMA lookup through `pcibus_to_node()`, which the common PCI add-device path uses when setting `dev->numa_node`.

## Risks
- PHB I/O mappings are manually managed virtual mappings; incorrect size/alignment calculations can corrupt the I/O aperture or overlap reserved regions.
- P2P bridge unmapping depends on hash flushes rather than PTE teardown; this is intentionally architecture-specific and would need revisiting for other MMU models.
- The MacRISC4 AGP bus-0 special case is a compatibility hack that can surprise any code expecting a literal bus 0 lookup.

## Test/Build Signals
- Build signals: `subsys_initcall_sync(pcibios_init)`, exported map/unmap helpers, and NUMA export on `CONFIG_NUMA`.
- Runtime signals:
  - boot logs for `"PCI: Probing PCI hardware"` and per-PHB I/O mapping debug output
  - hotplug/remove paths that call `pcibios_map_io_space()` / `pcibios_unmap_io_space()`
  - user-space `pciconfig_iobase` consumers on PPC64 and Book3S hash-MMU systems.
