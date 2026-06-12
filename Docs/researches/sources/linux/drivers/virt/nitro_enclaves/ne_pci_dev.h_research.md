# Research: sources/linux/drivers/virt/nitro_enclaves/ne_pci_dev.h

## Purpose
Defines the Nitro Enclaves PCI device MMIO register layout, command protocol payloads, device state, and exported PCI request/driver interfaces.

## Important APIs/Data Structures
Important constants include `PCI_DEVICE_ID_NE`, `PCI_BAR_NE`, `NE_ENABLE`, `NE_VERSION`, `NE_COMMAND`, `NE_EVTCNT`, `NE_SEND_DATA`, `NE_RECV_DATA`, `NE_VEC_REPLY`, and `NE_VEC_EVENT`. Command types are in `enum ne_pci_dev_cmd_type`. Payloads include `enclave_start_req`, `slot_alloc_req`, `slot_free_req`, `slot_add_mem_req`, `slot_add_vcpu_req`, `slot_info_req`, and `ne_pci_dev_cmd_reply`. `struct ne_pci_dev` stores MMIO base, reply waitqueue, enclave list, event workqueue, and mutexes.

## Control Flow
This header declares `ne_do_request()` and `ne_pci_driver`; the C files implement the request submission, IRQ handling, and device registration flows.

## Dependencies
Depends on PCI IDs, atomics, waitqueues, lists, mutexes, and PCI core types.

## Integration Points
`ne_misc_dev.c` uses the command payload structs and `ne_do_request()` for enclave lifecycle operations. `ne_pci_dev.c` implements the PCI driver declared here.

## Risks
Send/receive MMIO buffer sizes are fixed at 240 bytes; command payload structures must remain within those bounds. Reply fields are multiplexed by command, so callers must interpret only valid fields.

## Test/Build Signals
Build tests catch command struct size regressions only indirectly through runtime checks in `ne_do_request()`. Runtime tests should validate every command used by the misc path and event handling via MSI-X vectors.
