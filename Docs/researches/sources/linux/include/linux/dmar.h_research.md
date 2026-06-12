# Research: sources/linux/include/linux/dmar.h

## Purpose
This header defines Intel DMAR/VT-d table, remapping, interrupt remapping, and fault interrupt interfaces used by Intel IOMMU code.

## Important APIs/data structures
- `struct dmar_dev_scope`, `struct dmar_drhd_unit`, `struct dmar_pci_path`, and `struct dmar_pci_notify_info` describe ACPI DMAR device scopes, DRHD units, and hotplug notification paths.
- Iteration helpers such as `for_each_drhd_unit()`, `for_each_active_drhd_unit()`, `for_each_iommu()`, and `for_each_dev_scope()` wrap RCU list traversal with DMAR locking checks.
- DMAR setup/probe APIs include `dmar_table_init()`, `dmar_dev_scope_init()`, `detect_intel_iommu()`, scope allocation/free/insert/remove, hotplug notifications, and resource parser callbacks.
- `struct irte` models interrupt-remapping table entries for remapped and posted interrupt modes; `dmar_copy_shared_irte()` copies the shared IRTE fields.
- MSI/fault APIs include `dmar_msi_unmask()`, `dmar_msi_mask()`, `dmar_msi_write()`, `dmar_set_interrupt()`, `dmar_fault()`, `dmar_alloc_hwirq()`, and `dmar_free_hwirq()`.

## Control flow
When DMAR table support is enabled, initialization parses ACPI DMAR data into `dmar_drhd_units`, builds device scopes, detects Intel IOMMU capability, and registers bus/hotplug handling. Iteration macros let IOMMU code walk active remapping units under `dmar_global_lock` or during boot. IRQ-remapping paths fill `struct irte`, allocate hardware IRQs, and install MSI/fault handlers.

## Dependencies
The header depends on ACPI, PCI, MSI, RCU lists, rwsems, IRQ return types, and config gates for `CONFIG_DMAR_TABLE`, `CONFIG_INTEL_IOMMU`, `CONFIG_IRQ_REMAP`, and `CONFIG_DMAR_DEBUG`.

## Integration points
It integrates ACPI DMAR discovery with Intel IOMMU initialization, PCI device hotplug, interrupt remapping, posted interrupts, fault reporting, and architecture interrupt allocation.

## Risks
The traversal macros assume callers hold the right lock or are in boot state. Packed hotplug path data and exact IRTE bit layouts are hardware ABI sensitive. Config-disabled stubs return success or no-op in several paths, so callers must not treat every successful stub as evidence that remapping hardware exists.

## Test/build signals
Build coverage depends on Intel IOMMU/IRQ-remap configs. Runtime signals include successful DMAR table parsing, nonignored DRHD units, correct device scope updates on hotplug, working fault interrupts, and stable interrupt delivery after IRTE programming.
