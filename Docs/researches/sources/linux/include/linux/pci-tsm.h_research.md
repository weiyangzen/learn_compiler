# Research: sources/linux/include/linux/pci-tsm.h

## Purpose
Declares PCI TEE Security Manager interfaces for confidential PCIe links, TDISP/DSM interactions, device security lock/unlock, DOE transfer support, and guest request mediation.

## Important APIs/Data Structures
`struct pci_tsm_ops` groups mutually exclusive link operations and device-security operations. Link operations probe/remove TSM context, connect/disconnect secure links, bind/unbind TDIs, and handle guest requests. Device-security operations lock/unlock functions. `struct pci_tdi` binds a PCI device to a KVM TEE VM and TDI ID. `struct pci_tsm` stores PCI, DSM, TSM device, and TDI associations. `struct pci_tsm_pf0` wraps PF0 context with a mutex and DOE mailbox. `enum pci_tsm_req_scope` classifies guest requests as info, state change, debug read, or debug write.

## Control Flow
`is_pci_tsm_pf0()` filters devices to PCIe non-virtual function 0 endpoints, upstream ports, or RC endpoints with IDE or TEE capability. With `CONFIG_PCI_TSM`, callers register/unregister TSM devices, construct link/PF0 contexts, perform DOE transfers, bind/unbind TDIs, construct TDI records, and forward guest requests. Disabled builds make registration successful but TDI binding and guest requests fail with `-ENXIO`.

## Dependencies
Includes mutex, PCI, and sockptr headers. It references KVM, TSM devices, PCI DOE mailboxes, PCIe device types/capabilities, and kernel taint/security policy concepts in request scopes.

## Integration Points
Low-level TSM/DSM drivers, PCI IDE/DOE code, and virtualization code use this header to establish secure PCIe device assignment and mediate TVM-to-TSM requests.

## Risks
The operations are security-sensitive. Request scopes must prevent host-affecting or secret-exposing commands, with debug write requiring elevated privilege and tainting. Locking comments specify rwsem and DSM mutex expectations; violating them can race TSM unregistration or connect/disconnect. Device classification in `is_pci_tsm_pf0()` must match PCIe capability semantics.

## Test/Build Signals
Build coverage should include `CONFIG_PCI_TSM` enabled and disabled. Runtime signals include TSM registration, PF0 constructor/destructor, DOE transfer results, IDE/connect state, TDI bind/unbind, guest request authorization by scope, and disabled-path `-ENXIO` handling.
