# Research: sources/linux/drivers/xen/xen-pciback/vpci.c

## Purpose
`vpci.c` implements the default Xen PCI backend layout where exported physical PCI devices are presented to the guest on a synthetic PCI domain 0, bus 0, with compact virtual slots. It hides host topology while preserving function numbers for multifunction devices when possible.

## Important APIs and Data Structures
- `struct vpci_dev_data` holds 32 virtual slot lists and a mutex protecting them.
- Each slot list contains `struct pci_dev_entry` nodes from `pciback.h`.
- `xen_pcibk_vpci_backend` supplies the `struct xen_pcibk_backend` implementation for init/free/find/publish/release/add/get.
- `match_slot()` checks whether two physical devices share the same host domain, bus, and slot.

## Control Flow
`__xen_pcibk_init_devices()` allocates and initializes the 32 virtual slot lists for a backend instance. `__xen_pcibk_add_pci_dev()` rejects bridge devices, allocates a list entry, then either places a device into an existing virtual slot matching the physical slot or finds the first empty virtual slot. Virtual functions at function 0 are kept from forcing a multifunction slot grouping. After placement it calls the Xenbus publish callback with guest-visible BDF `0000:00:<slot>.<func>`.

`__xen_pcibk_get_pci_dev()` maps guest requests back to a `pci_dev` by requiring domain 0 and bus 0, then searching the virtual slot list for the function. Release removes the entry, optionally locks the device, and returns it to pcistub through `pcistub_put_pci_dev()`. `__xen_pcibk_get_pcifront_dev()` performs the reverse mapping for AER messages.

## Dependencies
The file depends on Linux list, slab, PCI, and mutex primitives plus the `pciback.h` backend contract. It depends on Xenbus only indirectly for fatal error reporting through `pdev->xdev`.

## Integration Points
`xen-pciback/xenbus.c` selects this backend by default and uses its callbacks to add devices, publish roots, release devices, and resolve guest BDFs. `pciback_ops.c` uses its `get` callback to service frontend config/MSI requests. `pci_stub.c` uses its `find` mapping indirectly during AER forwarding.

## Risks
Only 32 virtual slots are available; running out returns `-ENOMEM` and emits a fatal Xenbus error. Bridges are rejected, so guests cannot receive a synthetic topology containing bridge hierarchy. The algorithm preserves physical function numbers, which means sparse function layouts can expose nonzero functions in a virtual slot. Correct cleanup depends on removing list entries before returning devices to pcistub.

## Test and Build Signals
Expected runtime logs include `vpci: assign to virtual slot ...`. Tests should cover adding several devices from the same physical slot, SR-IOV virtual functions, slot exhaustion, bridge rejection, BDF reverse lookup for AER, and release cleanup that calls back into `pcistub_put_pci_dev()`.
