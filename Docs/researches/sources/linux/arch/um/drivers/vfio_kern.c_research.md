# Research: sources/linux/arch/um/drivers/vfio_kern.c

## Purpose
- Implements the kernel-facing half of UML VFIO passthrough by exposing a synthetic PCI device, wiring config/BAR accessors, and translating eventfds into UML IRQ handling.

## Important APIs/Data Structures
- Key types include declared structs `uml_vfio_intr_ctx`, `uml_vfio_device`, `uml_vfio_group`.
- Primary callable surface includes `uml_vfio_set_container`, `uml_vfio_unset_container`, `uml_vfio_open_group`, `uml_vfio_release_group`, `uml_vfio_interrupt`, `uml_vfio_activate_irq`, `uml_vfio_deactivate_irq`, `uml_vfio_update_msix_cap`, `uml_vfio_user_update_irqs`, `le16_to_cpup`, `le32_to_cpup`, `le64_to_cpup`.
- Important constants/macros include `pr_fmt`, `to_vdev`.

## Control Flow
- Group lifetime starts with `uml_vfio_open_group()`, which caches `struct uml_vfio_group` objects, binds them to the singleton container via `uml_vfio_set_container()`, and reference-counts shared use.
- Device registration builds a `struct uml_vfio_device`, exposes it through the synthetic `um_pci_device` callbacks, and lazily activates IRQ vectors with `uml_vfio_activate_irq()` when MSI-X entries are used.
- Config/BAR operations flow through wrapper callbacks such as `uml_vfio_cfgspace_read()` and `uml_vfio_bar_read()`, which delegate actual device access to `vfio_user.c` while keeping MSI-X shadow state coherent in UML.

## Dependencies
- It directly includes `linux/module.h`, `linux/logic_iomem.h`, `linux/mutex.h`, `linux/list.h`, `linux/string.h`, `linux/unaligned.h`, `irq_kern.h`, `init.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Driver dependencies lean on the UML host abstraction layer (`os.h`, `um_malloc.h`, IRQ helpers, or logic-I/O helpers) rather than direct host syscalls alone.

## Integration Points
- This file bridges UML's internal PCI emulation layer from `virt-pci.h` with host VFIO operations declared in `vfio_user.h`.
- It also plugs into the UML IRQ core through `um_request_irq()`, `add_sigio_fd()`, and `generic_handle_irq()`, so host eventfds become guest PCI interrupts.
- The synthetic PCI device it registers is the surface that guest drivers ultimately probe, making this file the architecture glue between VFIO passthrough and UML PCI enumeration.

## Risks
- Container and group sharing rely on refcount correctness across several global lists and mutexes; lifetime bugs would leak groups or detach a live device from its container.
- MSI-X state is partially shadowed in guest-visible config/BAR space, so stale table data or missed interrupt deactivation can desynchronize guest state from the VFIO device.
- Interrupt delivery depends on edge-triggered host reads from eventfds; mishandling `EAGAIN`, cleanup ordering, or reactivation can leave vectors stuck or spuriously re-fired.

## Test/Build Signals
- The file contains no dedicated self-test logic, so validation comes from successful UML builds and the subsystem behavior that exercises these entry points at boot or runtime.
