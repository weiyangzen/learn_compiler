# Research: sources/linux/drivers/xen/xen-pciback/pciback.h

## Purpose
`pciback.h` is the private interface for Xen PCI backend files. It defines the shared backend device state, per-PCI-device backend metadata, backend layout abstraction, and cross-file entry points for PCI device ownership, virtual config-space access, frontend event handling, and Xenbus registration.

## Important APIs and Data Structures
- `struct xen_pcibk_device` represents one Xenbus pci backend instance, including backend-specific `pci_dev_data`, `dev_lock`, Xenbus watch, event-channel IRQ, shared page pointer, operation flags, work item, and current `xen_pci_op`.
- `struct xen_pcibk_dev_data` is stored in `pci_set_drvdata()` for each seized PCI device and tracks virtual config fields, saved PCI state, permissive/interrupt flags, fake ISR state, IRQ number, and dynamic IRQ name.
- `struct xen_pcibk_backend` abstracts guest-visible topology with `init`, `free`, `find`, `publish`, `release`, `add`, and `get` methods.
- Inline wrappers such as `xen_pcibk_add_pci_dev()`, `xen_pcibk_get_pci_dev()`, and `xen_pcibk_publish_pci_roots()` dispatch through the selected backend.
- Flag definitions `PDEVF_op_active`, `PCIB_op_pending`, and `EOI_pending` coordinate frontend ops, AER acknowledgments, and late EOI behavior.

## Control Flow
The header itself has no runtime flow, but it establishes the call graph used by the implementation. Xenbus allocates a `xen_pcibk_device`, initializes backend layout through `xen_pcibk_init_devices()`, adds PCI devices through `xen_pcibk_add_pci_dev()`, maps frontend shared memory, and dispatches event-channel interrupts to `xen_pcibk_handle_event()`. `pciback_ops.c` schedules `xen_pcibk_do_op()` work and uses `xen_pcibk_lateeoi()` to complete late-EOI interrupts. `pci_stub.c` and config-space code share `xen_pcibk_dev_data`.

## Dependencies
The header depends on Linux PCI, interrupts, list, spinlock, mutex/workqueue/atomic primitives, Xenbus, Xen event APIs, and Xen PCI frontend/backend interface definitions from `xen/interface/io/pciif.h`.

## Integration Points
It is the common contract between `pci_stub.c`, `pciback_ops.c`, `vpci.c`, `xenbus.c`, the passthrough backend, and config-space modules outside the listed set. It also exposes `xen_pcibk_xenbus_register()` and `xen_pcibk_xenbus_unregister()` to module initialization in `pci_stub.c`.

## Risks
The inline backend wrappers return generic `-1` on missing backend hooks, which is less descriptive than normal errno values. `xen_pcibk_lateeoi()` assumes the event-channel IRQ and `_EOI_pending` bit are coherent. The shared structures are touched from IRQ, workqueue, Xenbus, sysfs, and PCI remove paths, so callers must respect locking conventions not enforced by the header.

## Test and Build Signals
Compile-time signals include availability of `CONFIG_XEN_PCIDEV_BACKEND`, Xen headers, and PCI headers. Runtime correctness is visible through successful backend selection, correct event-channel EOI behavior, no stale `op_work` on disconnect, and stable `pci_dev` drvdata across seize/export/release cycles.
