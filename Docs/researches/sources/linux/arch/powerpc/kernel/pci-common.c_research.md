# Research: sources/linux/arch/powerpc/kernel/pci-common.c

## Purpose
This file is the shared PowerPC PCI architecture layer used by both 32-bit and 64-bit kernels. It owns PCI host bridge (`pci_controller`) allocation, PCI domain numbering, early PHB discovery/scanning, resource normalization/allocation, IRQ line mapping, legacy I/O helpers, and several `pcibios_*` hooks that connect generic PCI core behavior to PowerPC platform callbacks in `ppc_md` and per-controller `controller_ops`.

## Important APIs/Data Structures
- `LIST_HEAD(hose_list)`, `phb_bitmap`, and `hose_spinlock`: global registry and numbering state for all PHBs.
- `struct pci_controller`: central per-host-bridge object. This file fills `global_number`, `dn`, `bus`, I/O and memory resources, bus-number resource, node affinity, and `controller_ops`.
- `pcibios_alloc_controller()`, `pcibios_free_controller()`, `pcibios_free_controller_deferred()`: lifecycle entry points for PHB creation/destruction.
- `pci_domain_nr()`, `pci_find_hose_for_OF_device()`, `pci_find_controller_for_domain()`: lookup helpers used by other PowerPC PCI code.
- `pci_process_bridge_OF_ranges()`: parses OF `ranges` into `hose->io_resource`, `hose->mem_resources[]`, offsets, ISA window metadata, and I/O base mapping state.
- `pcibios_scan_phb()`: creates the root bus, attaches PHB resources, chooses probe mode, and triggers either OF-based or config-space-based scanning.
- Resource management helpers:
  - `pcibios_fixup_resources()`, `pcibios_fixup_bridge()`
  - `pcibios_allocate_bus_resources()`, `pcibios_allocate_resources()`
  - `pcibios_resource_survey()`, `pcibios_claim_one_bus()`, `pcibios_finish_adding_to_bus()`
- IRQ/interrupt helpers:
  - `pci_read_irq_line()`
  - `ppc_pci_unmap_irq_notifier`
  - `struct pci_intx_virq`
- Legacy access/mapping helpers:
  - `pci_legacy_read()`, `pci_legacy_write()`
  - `pci_mmap_legacy_page_range()`
  - `pci_iobar_pfn()`, `pci_phys_mem_access_prot()`
  - `pci_address_to_pio()`, `pcibios_vaddr_is_ioport()`
- Early config-space helpers:
  - `fake_pci_bus()`
  - `early_read_config_*()`, `early_write_config_*()`
  - `early_find_capability()`

## Control Flow
- Boot-time PHB discovery starts in `discover_phbs()` via `ppc_md.discover_phbs()`. Platform code populates `hose_list` using `pcibios_alloc_controller()`.
- `pcibios_alloc_controller()` assigns a unique domain number by combining OF-derived IDs with a bitmap-backed fallback allocator, links the controller into `hose_list`, pins the OF node, and sets NUMA metadata on PPC64.
- During PCI initialization, architecture-specific frontends (`pci_32.c` / `pci_64.c`) iterate `hose_list` and call `pcibios_scan_phb()`.
- `pcibios_scan_phb()` maps/setup PHB I/O space, converts PHB windows into a resource list, creates the root bus with `pci_create_root_bus()`, and chooses between `of_scan_bus()` and generic `pci_scan_child_bus()`.
- Device resource cleanup occurs in `pcibios_fixup_resources()`, which zero-bases or marks resources `IORESOURCE_UNSET` when the firmware left them unassigned or when global reassignment is requested.
- Bridge resource cleanup occurs in `pcibios_fixup_bridge()`, which uses `pcibios_uninitialized_bridge_resource()` heuristics to detect unusable bridge windows and clears them for reassignment.
- Global resource survey then:
  - claims bridge windows recursively with `pcibios_allocate_bus_resources()`
  - claims already-enabled device BARs in two passes with `pcibios_allocate_resources()`
  - reserves low legacy I/O and VGA regions with `pcibios_reserve_legacy_regions()`
  - calls `pci_assign_unassigned_resources()` unless `PCI_PROBE_ONLY` is set.
- Hotplug paths reuse the same resource logic through `pcibios_claim_one_bus()` and `pcibios_finish_adding_to_bus()`.
- Per-device post-add handling in `pcibios_bus_add_device()` sets NUMA node, DMA ops/offset, optional platform DMA setup, and default IRQ mapping.
- Runtime removal of PCI devices triggers the registered bus notifier, which drops a reference on tracked INTx mappings and disposes orphaned virqs when the last user disappears.

## Dependencies
- Generic PCI core: `pci_create_root_bus()`, `pci_scan_child_bus()`, `pci_assign_unassigned_resources()`, `pci_bus_add_devices()`, resource and fixup helpers from `drivers/pci/pci.h`.
- OF / firmware interfaces: `of_get_pci_domain_nr()`, `of_alias_get_id()`, `of_pci_range_parser_init()`, `for_each_of_pci_range()`, `of_irq_parse_and_map_pci()`.
- PowerPC platform hooks:
  - `ppc_md.*` callbacks like `discover_phbs`, `pcibios_fixup`, `pci_irq_fixup`, `pcibios_fixup_resources`, `pcibios_default_alignment`, SR-IOV hooks.
  - `struct pci_controller::controller_ops` callbacks such as `probe_mode`, `dma_bus_setup`, `dma_dev_setup`, `window_alignment`, `setup_bridge`, `enable_device_hook`.
- IRQ core: `irq_create_mapping()`, `irq_dispose_mapping()`, `irq_set_irq_type()`, `irq_domain`.
- Memory mapping helpers: `remap_pfn_range()`, `pgprot_noncached()`, `pgprot_noncached_wc()`, `shmem_zero_setup()`.

## Integration Points
- Used by `pci_32.c` and `pci_64.c` as the common PHB scanning and resource-management backend.
- Called by hotplug code in `pci-hotplug.c` through `pcibios_finish_adding_to_bus()`.
- Consumed by OF scan code in `pci_of_scan.c` through `pci_domain_nr()`, bus/resource conversion helpers, and PHB metadata.
- Interacts with `pci_dn.c` indirectly because PHBs/root buses are tied to OF nodes and domains.
- Exposes symbols relied on by platform-specific PowerPC PCI host bridge implementations and EEH/MSI subsystems.

## Risks
- PHB numbering correctness depends on a mix of OF properties, aliases, and `reg`; collisions are prevented, but unexpected firmware properties can still change domain numbering across boots.
- Resource fixup heuristics intentionally reinterpret firmware state. Misclassification can cause unnecessary BAR/window reassignment or lost bridge apertures.
- Legacy mmap path intentionally fakes missing legacy memory with zero-backed mappings for user-space compatibility; this can hide platform mistakes.
- INTx virq lifetime is reference-counted outside the generic PCI core, so notifier ordering or unusual device teardown paths can leak mappings or dispose them too early if assumptions change.
- `pci_process_bridge_OF_ranges()` supports only one I/O range and three memory ranges; extra windows are logged and skipped.

## Test/Build Signals
- Build signals: multiple `EXPORT_SYMBOL*`, `DECLARE_PCI_FIXUP_*`, `arch_initcall()`, and `core_initcall()` registrations indicate this file is part of early boot and generic PCI integration.
- Functional signals to watch:
  - boot logs for `"PCI: Probing PCI hardware"`, `"PCI host bridge ... ranges"`, `"Cannot allocate resource region"`, and probe mode debug lines.
  - hotplug add/remove flows exercising `pcibios_finish_adding_to_bus()` and the INTx notifier.
  - `/proc/bus/pci` legacy mmap/read paths and `/dev/mem` behavior via `pci_phys_mem_access_prot()`.
  - platform boots with `PCI_PROBE_ONLY`, `PCI_REASSIGN_ALL_RSRC`, or SR-IOV enabled to cover the major branches.
