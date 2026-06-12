# Research: sources/linux/drivers/xen/xen-pciback/pci_stub.c

## Purpose
`pci_stub.c` is the Xen PCI backend stub driver. It seizes host PCI devices in dom0/backend domain before normal drivers bind to them, initializes the xen-pciback virtual configuration model, resets and quarantines devices between guests, exposes driver sysfs controls for adding/removing BDFs and quirks, and forwards PCIe AER recovery steps to a capable pcifront guest.

## Important APIs and Data Structures
- `struct pcistub_device_id` records BDF selectors requested through `hide=` or `new_slot`.
- `struct pcistub_device` wraps a `struct pci_dev`, a refcount, per-device lock, optional current `xen_pcibk_device *pdev`, and ACPI GSI state.
- Global lists `pcistub_device_ids`, `pcistub_devices`, and `seized_devices` track requested slots, initialized devices, and devices held until late init.
- Exported functions `pcistub_get_pci_dev_by_slot()` and `pcistub_put_pci_dev()` are the ownership handoff API used by xen-pciback Xenbus/backend layout code.
- `xen_pcibk_error_handler` provides PCI error recovery callbacks.
- Driver attributes include `new_slot`, `remove_slot`, `slots`, `quirks`, `permissive`, `allow_interrupt_control`, `irq_handlers`, and `irq_handler_state`.

## Control Flow
Initialization starts at `xen_pcibk_init()`: dom0-only gating, config-space initialization, PCI stub registration, delayed device initialization, Xenbus backend registration, optional SR-IOV bus notifier, and optional Xen ACPI GSI hook. `pcistub_init()` parses the `hide=` module parameter, registers `xen_pcibk_pci_driver`, and creates sysfs driver files. PCI probe checks driver override or BDF match, rejects unsupported header types, allocates a `pcistub_device`, and either initializes it immediately or queues it until `pcistub_init_devices_late()`. Initialization allocates `xen_pcibk_dev_data`, initializes virtual config space, enables and saves device state, prepares MSI-X with Xen physdev if present, resets the device, records ACPI GSI for PVH dom0 when configured, and marks the device assigned.

When Xenbus wants to export a device, `pcistub_get_pci_dev_by_slot()` finds the matching stub entry, sets `psdev->pdev` if unused, and returns the `pci_dev`. When the guest releases it, `pcistub_put_pci_dev()` resets hardware, restores saved config, resets virtual config fields, clears interrupt-control permission, unregisters Xen ownership, clears `psdev->pdev`, and drops the reference. Remove/unbind handles still-in-use devices by warning and calling `xen_pcibk_release_pci_dev()`.

AER callbacks find the assigned stub device under `pcistub_sem`, validate guest ownership and AER support, populate `sh_info->aer_op`, notify the frontend over the event channel, wait on `xen_pcibk_aer_wait_queue`, and kill/mark the domain through Xenstore on missing support or timeout.

## Dependencies
This file depends on Linux PCI core, PCI error recovery, sysfs driver attributes, krefs, spinlocks/rwsems, Xen events, Xen physdev operations, Xen device ownership helpers, optional Xen ACPI helpers, and xen-pciback config-space/quirk helpers declared in `pciback.h`, `conf_space.h`, and `conf_space_quirks.h`.

## Integration Points
It integrates upward with `xen-pciback/xenbus.c` through `pcistub_get_pci_dev_by_slot()` and `pcistub_put_pci_dev()`, with `vpci.c` or passthrough layout via `xen_pcibk_release_pci_dev()`, with `pciback_ops.c` through shared `xen_pcibk_dev_data`, and with Xenstore for AER failure signaling. It registers a PCI driver named `pciback` and a Xen backend alias `xen-backend:pci`.

## Risks
The code handles real hardware ownership, so reset ordering, saved-state restore, MSI/MSI-X teardown, and interrupt handler state are high risk. `common_process()` waits up to `300*HZ` for frontend AER response, so stuck guests delay recovery. Sysfs controls can enable permissive config-space access and interrupt control, both explicitly unsafe if misused. The comment around bridge export notes unresolved isolation risks for devices under bridges. SR-IOV unbind handling releases VFs when a PF unbinds, which can surprise users if device ownership is still active.

## Test and Build Signals
Build coverage depends on `CONFIG_XEN_PCIDEV_BACKEND`, `CONFIG_PCI`, optional `CONFIG_PCI_IOV`, `CONFIG_XEN_ACPI`, and MSI support. Runtime signals include `hide=` parsing errors, sysfs attribute behavior under `/sys/bus/pci/drivers/pciback/`, PCI probe/remove logs, `xen_pcibk_config_init_dev()` failures, Xen physdev MSI-X prepare/release warnings, AER recovery logs, and successful registration of both the PCI driver and xen-pciback Xenbus backend.
