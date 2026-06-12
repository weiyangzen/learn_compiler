# Research: sources/linux/drivers/misc/vmw_vmci/vmci_guest.c

## Purpose
`vmci_guest.c` implements the VMCI guest PCI personality. It probes VMware VMCI PCI devices, maps register access, allocates datagram and notification DMA buffers, negotiates device capabilities, sends/receives datagrams through port I/O or MMIO/DMA, handles interrupts, and exposes guest active/CID helpers to the rest of the driver.

## Important APIs/Data Structures
- `struct vmci_guest_device` stores PCI device pointer, I/O/MMIO bases, interrupt-vector mode, datagram buffers, notification bitmap, DMA addresses, and DMA completion waitqueue.
- `vmci_pdev` is the exported singleton PCI device pointer.
- `vmci_dev_g` is the active guest device used by `vmci_send_datagram()`.
- `vmci_guest_code_active()`, `vmci_get_vm_context_id()`, and `vmci_use_ppn64()` expose guest state.
- `vmci_send_datagram()` sends a datagram to the device/hypervisor under a spinlock and is exported.
- PCI driver hooks `vmci_guest_probe_device()` and `vmci_guest_remove_device()` manage device lifetime.

## Control Flow
Probe enables the PCI device, prefers MMIO register access when BAR1 matches VMCI MMIO size, falls back to I/O ports when allowed, allocates either DMA buffers or a vmalloc datagram buffer, enables bus mastering, reads device capabilities, selects PPN width, optionally allocates/registers a notification bitmap, verifies host capabilities, subscribes to context-ID update events, allocates MSI-X/MSI/legacy IRQs, enables interrupt masks, stores driver data, increments guest-device count, and calls the VSOCK callback for guest activation.

Datagram send holds `vmci_dev_spinlock` with IRQs disabled to serialize multi-page device access and avoid interrupt reentrancy. MMIO/DMA sends write a prepared buffer header/address and spin until device completion; legacy sends use repeated I/O writes.

Interrupt handling dispatches datagrams, scans notification bitmaps, and wakes DMA waiters. With exclusive MSI-X vectors, datagram, notification, and DMA completion each have their own handler; otherwise the shared handler reads and clears interrupt cause bits. Datagram receive reads one or more datagrams into the buffer, handles page-boundary behavior for legacy I/O, dispatches hypervisor event datagrams to `vmci_event_dispatch()`, and other datagrams to registered guest handlers.

Remove reverses runtime state: guest endpoints exit, event subscription is removed, global device pointers are cleared, the device is reset, IRQs/vectors are freed, notification/datagram buffers are released, and MMIO is unmapped.

## Dependencies
This file depends on VMCI public definitions/API, Linux PCI/IRQ/DMA/MMIO/vmalloc/moduleparam primitives, and local datagram, doorbell, context, driver, and event modules.

## Integration Points
- `vmci_driver.c` calls `vmci_guest_init()` and `vmci_guest_exit()`.
- `vmci_datagram.c`, `vmci_doorbell.c`, and `vmci_queue_pair.c` send hypervisor/device datagrams through `vmci_send_datagram()`.
- `vmci_doorbell.c` uses guest notification bitmap registration and scanning.
- `vmci_queue_pair.c` uses `vmci_pdev` and PPN-width state for DMA-backed queue-pair page lists.
- VSOCK transport is notified when guest personality becomes active.

## Risks
- `vmci_dev_g` is a singleton protected by `vmci_dev_spinlock`; send paths must not access device state without the lock.
- MMIO/DMA read waits on a buffer header `busy` flag signaled by interrupt; interrupt masking or missed wakeups can hang waits.
- Probe has many staged resources; unwind paths must remain aligned with successful allocation steps.
- Legacy I/O datagram parsing handles partial/page-boundary datagrams; malformed device data can stress skip/drop logic.
- Capability negotiation and PPN-width selection must match queue-pair message encoding.

## Test/Build Signals
- Build should include PCI, DMA, and VMCI guest configuration coverage.
- Runtime tests should cover probe/remove, MSI-X/MSI/legacy IRQ modes, MMIO/DMA and I/O-port datagram paths, notification bitmap interrupts, context-ID update events, and guest endpoint cleanup on device removal.
