# Research: sources/linux/drivers/xen/xen-pciback/xenbus.c

## Purpose
`xenbus.c` implements the Xenbus side of xen-pciback. It negotiates backend state with pcifront, reads backend device configuration from Xenstore, exports and hotplugs PCI devices, maps the frontend shared operation page, binds the event channel, and tears everything down on frontend shutdown or backend removal.

## Important APIs and Data Structures
- `alloc_pdev()` creates `struct xen_pcibk_device`, initializes locking, backend layout, event state, and operation work.
- `xen_pcibk_do_attach()` maps `pci-op-ref` and binds `event-channel` to `xen_pcibk_handle_event()`.
- `xen_pcibk_setup_backend()` performs initial Xenstore-driven device export.
- `xen_pcibk_reconfigure()` handles hot-add and hot-remove substates.
- `xen_pcibk_frontend_changed()` is the Xenbus state-machine callback for the frontend.
- `xen_pcibk_driver` registers as a backend driver for Xenbus device type `pci`.
- `xen_pcibk_backend` is selected as either `vpci` or passthrough by module parameter.

## Control Flow
Probe allocates backend state, switches the backend node to `InitWait`, registers a watch on its Xenstore node, and invokes the watch once in case configuration already exists. Setup reads `num_devs` and `dev-N` BDFs, obtains each device from pcistub, adds it to the selected backend layout, publishes `vdev-N` and root nodes, marks per-device state `Initialised`, and switches the backend to `Initialised`. If the frontend has already published `pci-op-ref`, `event-channel`, and matching `magic`, attach maps the shared page, binds the event channel, and switches to `Connected`.

Reconfigure reads each `state-N`: `Initialising` triggers device export and root publication; `Closing` reads `vdev-N` and releases that guest-visible device. Frontend state changes call attach, reconfigure, disconnect, or unregister depending on `Initialised`, `Reconfiguring`, `Connected`, `Closing`, `Closed`, or `Unknown`.

## Dependencies
This file depends on Xenbus store APIs, Xen grant mapping helpers, Xen event binding with late EOI, Linux workqueues and vmalloc helpers, and the xen-pciback backend abstraction from `pciback.h`.

## Integration Points
It is registered by `pci_stub.c` module init through `xen_pcibk_xenbus_register()`. It obtains physical devices from `pci_stub.c`, maps topology through `vpci.c` or passthrough backend, and binds events serviced by `pciback_ops.c`. It publishes Xenstore keys consumed by pcifront: `vdev-N`, `root-N`, `root_num`, backend `state`, and device substates.

## Risks
The Xenbus state machine is sensitive to duplicate watches and stale frontend/backend states; guards compare current state before setup/reconfigure/attach. `xen_pcibk_reconfigure()` currently returns `0` even when internal `err` is set at exit, so callers cannot rely on its return value. Attach failure after ring mapping must be paired with disconnect cleanup. Hot-remove depends on `vdev-N` still being parseable. The `passthrough` mode changes guest-visible topology and may expose hardware assumptions to guests.

## Test and Build Signals
Signals include module parameter `passthrough`, registration log `backend is ...`, successful Xenbus backend device probe for type `pci`, Xenstore state transitions through `InitWait`, `Initialised`, and `Connected`, correct `magic` matching against `XEN_PCI_MAGIC`, and clean unmap/unbind on `Closing`/`Closed`.
