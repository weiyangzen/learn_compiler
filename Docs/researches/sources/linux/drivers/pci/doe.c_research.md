# Research: sources/linux/drivers/pci/doe.c

## Purpose
This file implements PCIe Data Object Exchange mailbox support. It discovers DOE extended capabilities, resets and caches mailbox features, exposes feature information through sysfs, and provides the synchronous `pci_doe()` request/response API used by other PCI subsystems.

## Important APIs/data structures
- `struct pci_doe_mb` stores one DOE mailbox: PCI device, capability offset, feature xarray, waitqueue, ordered workqueue, flags, and optional sysfs attributes.
- `struct pci_doe_task` represents one request/response transaction and is processed by the mailbox state machine.
- `pci_doe()` is the exported synchronous exchange API.
- `pci_find_doe_mailbox()` returns the first mailbox supporting a vendor/type feature.
- `pci_doe_init()`, `pci_doe_destroy()`, and `pci_doe_disconnected()` manage per-device mailbox lifetime.
- `pci_doe_sysfs_group`, `pci_doe_sysfs_init()`, and `pci_doe_sysfs_teardown()` expose discovered feature names.

## Control flow
`pci_doe_init()` scans DOE extended capabilities and creates a mailbox for each one. Mailbox creation allocates an ordered workqueue, abort-resets the hardware, and performs DOE Discovery requests to cache supported features. `pci_doe()` builds a stack task, queues it, waits for completion, and returns the response length or an error. The worker sends headers and payload dwords, starts the mailbox, polls for data-ready/error with timeout and cancellation support, reads response dwords, flushes excess data, and aborts the mailbox on protocol errors.

## Dependencies
- Uses PCI config-space accessors and DOE register definitions from PCI headers.
- Uses xarrays for feature caches, ordered workqueues for serialized mailbox transactions, waitqueues for cancellation polling, and sysfs for feature exposure.
- Depends on the PCI core to own `pdev->doe_mbs` lifetime.

## Integration points
- Called by PCI device initialization/destruction paths to populate and tear down DOE mailboxes.
- Consumers use `pci_find_doe_mailbox()` followed by `pci_doe()` for protocols such as DOE Discovery and other vendor/type data objects.
- Sysfs exposes `doe_features` only when a device has cached DOE mailboxes.

## Risks
- DOE mailboxes may also be used by firmware; busy detection is best-effort and conflicting access can corrupt an exchange.
- The API permits arbitrary byte sizes, but hardware length is in dwords, so partial dword handling and caller endianness are important.
- If abort fails, the mailbox is marked dead and future submissions fail.
- Ordered workqueues serialize each mailbox, but callers must not assume exchanges on different mailboxes are globally ordered.

## Test/build signals
- Build with PCI DOE support and sysfs enabled/disabled to cover both code paths.
- Runtime signals include successful DOE Discovery cache population, `doe_features` files such as `0001:00`, and protocol-specific `pci_doe()` responses.
- Error tests should cover mailbox busy, timeout, status error, response header mismatch, and device disconnect cancellation.
