# Research: sources/linux/kernel/irq/msi.c

## Purpose
`msi.c` implements generic Message Signaled Interrupt support for PCI and non-PCI devices. It manages per-device MSI descriptor storage, creates global and per-device MSI irqdomains, allocates/frees Linux IRQs for MSI entries, programs MSI messages on activation and affinity changes, exposes sysfs entries, and supports wired-to-MSI bridge domains.

## Important APIs/Data Structures
- `struct msi_device_data` stores per-device MSI properties, a descriptor mutex, per-domain descriptor xarrays, and iterator state.
- `struct msi_ctrl` describes operations over a domain ID, hardware index range, and requested Linux IRQ count.
- Descriptor APIs include `msi_setup_device_data()`, `msi_domain_insert_msi_desc()`, `msi_domain_free_msi_descs_range()`, `msi_domain_first_desc()`, `msi_next_desc()`, `msi_domain_get_virq()`, `get_cached_msi_msg()`, and descriptor allocation/free helpers.
- Domain APIs include `msi_create_irq_domain()`, `msi_create_parent_irq_domain()`, `msi_create_device_irq_domain()`, `msi_remove_device_irq_domain()`, `msi_match_device_irq_domain()`, and `msi_get_domain_info()`.
- Allocation/free APIs include `msi_domain_alloc_irqs_range()`, `msi_domain_alloc_irqs_range_locked()`, `msi_domain_alloc_irqs_all_locked()`, `msi_domain_alloc_irq_at()`, `msi_device_domain_alloc_wired()`, `msi_domain_free_irqs_range()`, `msi_domain_free_irqs_all()`, and `msi_device_domain_free_wired()`.
- IRQ domain callbacks are collected in `msi_domain_ops`; default MSI domain operations live in `msi_domain_ops_default`.

## Control Flow
Device setup creates MSI devres, initializes each domain xarray, optionally imports a legacy global MSI domain, creates sysfs grouping, and installs a mutex. MSI domain creation fills default domain and chip callbacks, creates a hierarchical IRQ domain with MSI flags, and updates bus tokens. Per-device domains are built from a template, named from parent prefix, chip name, and device name, backed by either a named fwnode or the device fwnode, stored in `dev->msi.data->__domains[domid]`, and prepared through MSI domain ops.

IRQ allocation validates ranges, optionally allocates simple descriptors, prepares allocation info, decides whether early activation or reservation mode applies, iterates unassociated descriptors in the target xarray, sets descriptor-specific allocation data, calls `__irq_domain_alloc_irqs()`, attaches MSI descriptors to each virq, copies debug names, activates or reserves each virq, populates sysfs when requested, and rolls back through free paths on failure. Activation composes and writes MSI messages; deactivation writes a zero message. Affinity changes delegate to the parent irqchip, then recompute and write an MSI message unless the parent completed everything.

## Dependencies
The file depends on device core devres, xarray, mutexes, sysfs, PCI MSI state, irqdomain hierarchy, IRQ chip message composition/write callbacks, MSI domain templates and ops, irq descriptor MSI attachment, debugfs naming, CPU affinity descriptors, and architecture isolation checks.

## Integration Points
PCI MSI/MSI-X, platform MSI, IMS, VFIO-sensitive isolated MSI, and wired-to-MSI controllers use this layer. The IRQ domain core calls `msi_domain_alloc()`, `free()`, `activate()`, `deactivate()`, and `translate()` as part of hierarchical IRQ allocation. Sysfs exposes per-MSI IRQ mode entries under device `msi_irqs`. Security-sensitive paths query `msi_device_has_isolated_msi()` to determine whether a device's MSI writes are constrained by hardware/domain isolation.

## Risks
Descriptor storage must be accessed under the MSI descriptor mutex; iterator state is invalidated on unlock. PCI multi-MSI uses one descriptor for multiple virqs, making index-to-virq lookup special. Reservation mode is restricted because dummy vectors can create spurious interrupts if entries cannot be masked. Per-device domain templates and named fwnodes are retained on success; error paths must avoid freeing retained objects or leaking failed domains. Some exported symbols appear near related functions rather than immediately after the matching definition, so maintenance should verify symbol placement during refactors.

## Test/Build Signals
Build coverage varies with `CONFIG_PCI_MSI`, `CONFIG_SYSFS`, `CONFIG_PCI_MSI_ARCH_FALLBACKS`, `CONFIG_PCI_XEN`, and hierarchical IRQ domains. Runtime signals include successful MSI/MSI-X enablement, correct `/sys/.../msi_irqs/*` files, nonzero `msi_domain_get_virq()` results for allocated entries, clean free paths that leave xarrays empty at devres release, correct MSI message rewrites after affinity changes, and isolated MSI detection for VFIO-capable hardware.
