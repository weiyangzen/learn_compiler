# Research: sources/linux/include/linux/pci-doe.h

## Purpose
Declares PCIe Data Object Exchange mailbox lookup and transfer helpers.

## Important APIs/Data Structures
`struct pci_doe_mb` is an opaque DOE mailbox handle. Feature constants identify DOE discovery, CMA, and secure session object types. `pci_find_doe_mailbox()` locates a mailbox by PCI device, vendor, and type. `pci_doe()` sends a request buffer and receives a response buffer through a mailbox.

## Control Flow
Callers first locate a compatible DOE mailbox, then perform typed request/response exchanges by passing vendor/type identifiers and buffer sizes. The implementation handles mailbox protocol details outside this header.

## Dependencies
References `struct pci_dev`, `u16`, `u8`, and `size_t`; the needed PCI and type definitions are expected from includers or implementation units.

## Integration Points
PCI security and capability protocols such as CMA, secure sessions, and TSM/IDE support use DOE as a transport.

## Risks
Request and response sizes must match protocol expectations. Mailbox lookup can fail if firmware/device capability discovery is incomplete. Concurrent DOE users need implementation-level serialization.

## Test/Build Signals
Build signals include users compiling with opaque mailbox pointers. Runtime signals include successful discovery feature exchange and protocol-specific request/response validation.
