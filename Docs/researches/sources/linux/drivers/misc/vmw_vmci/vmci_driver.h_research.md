# Research: sources/linux/drivers/misc/vmw_vmci/vmci_driver.h

## Purpose
`vmci_driver.h` is the shared internal driver header for VMCI module-wide state, personality APIs, object tagging, datagram sending, and VSOCK callback integration.

## Important APIs/Data Structures
- `enum vmci_obj_type` identifies objects stored in file handles: VMX VM, context, socket, or unset.
- `struct vmci_obj` pairs an opaque pointer with an object type.
- `extern struct pci_dev *vmci_pdev` exposes the singleton VMCI PCI device to queue-pair and guest code.
- Declarations include `vmci_get_context_id()`, `vmci_send_datagram()`, VSOCK callback invocation, host/guest init/exit/activity functions, guest CID lookup, and `vmci_use_ppn64()`.

## Control Flow
The header does not implement flow, but it defines module boundaries: core code asks this layer whether host/guest code is active, sends datagrams through the guest device, and resolves the current context ID.

## Dependencies
It includes VMCI public definitions, waitqueue support, and local `vmci_queue_pair.h` and `vmci_context.h`. Those inclusions make it a broad dependency anchor for much of the VMCI driver.

## Integration Points
- `vmci_driver.c` implements module init, current context, and VSOCK callback functions.
- `vmci_guest.c` implements guest init/exit/activity, PCI device state, datagram sending, VM CID, and PPN width selection.
- `vmci_host.c` implements host init/exit/activity/user count.
- Queue-pair code uses `vmci_pdev` for DMA allocation and `vmci_use_ppn64()` for PPN encoding.

## Risks
- The singleton `vmci_pdev` assumption is called out in comments; code paths rely on only one VMCI PCI device.
- Broad header inclusions can create circular dependencies or larger rebuild surfaces.
- `struct vmci_obj` and `enum vmci_obj_type` represent file-private state contracts; mismatch with host file operations would break ioctl dispatch safety.

## Test/Build Signals
- Full VMCI module build is the primary signal because this header ties together most implementation files.
- Runtime tests should verify active-state transitions and that queue-pair DMA paths only run after `vmci_pdev` is set.
