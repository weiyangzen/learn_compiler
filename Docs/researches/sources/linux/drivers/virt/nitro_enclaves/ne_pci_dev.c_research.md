# Research: sources/linux/drivers/virt/nitro_enclaves/ne_pci_dev.c

## Purpose
Implements the Nitro Enclaves PCI transport. It probes the Amazon NE PCI device, maps MMIO registers, sets up MSI-X vectors, serializes command/reply traffic, handles out-of-band events, and registers/deregisters the userspace miscdevice through the shared `ne_devs` object.

## Important APIs/Data Structures
The exported command API is `ne_do_request()`. Internal helpers include `ne_submit_request()`, `ne_retrieve_reply()`, `ne_wait_for_reply()`, `ne_reply_handler()`, `ne_event_handler()`, `ne_event_work_handler()`, `ne_setup_msix()`, `ne_pci_dev_enable()`, `ne_pci_probe()`, `ne_pci_remove()`, and `ne_pci_shutdown()`. Device state is `struct ne_pci_dev`.

## Control Flow
Probe enables the PCI device, requests regions, maps BAR `PCI_BAR_NE`, stores driver data, sets up reply/event MSI-X handlers, disables and re-enables the NE device to select version, initializes waitqueues/lists/mutexes, stores `ne_devs.ne_pci_dev`, and registers the miscdevice. `ne_do_request()` validates command and buffer sizes, locks the PCI command mutex, writes payload to `NE_SEND_DATA`, writes command ID to `NE_COMMAND`, waits for reply interrupt, reads `NE_RECV_DATA`, and returns either device reply rc or success. Event IRQs queue work that scans running enclaves and wakes their poll waitqueues when state changes.

## Dependencies
Depends on PCI core, MSI-X IRQs, MMIO accessors, workqueues, waitqueues, atomics, Nitro command definitions from `ne_pci_dev.h`, and enclave state from `ne_misc_dev.h`.

## Integration Points
`ne_misc_dev.c` calls `ne_do_request()` for slot allocation, vCPU add, memory add, start, stop, free, and slot info. The PCI driver owns miscdevice registration, so `/dev/nitro_enclaves` exists only while a Nitro PCI device is probed and enabled.

## Risks
Command traffic is single-threaded through `pci_dev_mutex`; long waits use a 120-second timeout and are not interruptible. Event work calls `ne_do_request()` while holding enclave-list and enclave mutexes, so lock order must match release paths. Remove/shutdown deregister the miscdevice and clear `ne_devs.ne_pci_dev`, but active enclave fds must not race into stale PCI state.

## Test/Build Signals
Build with `CONFIG_NITRO_ENCLAVES`. Runtime validation should cover PCI probe/remove/shutdown, version/enable register failures, MSI-X setup/unwind, command timeout, negative reply rc propagation, event-driven enclave state change, and miscdevice availability tied to PCI presence.
