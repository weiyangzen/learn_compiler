# Research: sources/linux/include/linux/vmw_vmci_defs.h

## Purpose
This header defines the VMware VMCI protocol constants, resource identifiers, error codes, event payloads, datagram layouts, doorbell messages, queue pair messages, queue header helpers, and low-level device register/capability definitions.

## Important APIs/data structures
- Register offsets and bit definitions describe VMCI status, control, interrupt, capability, data in/out, result, and guest page-shift registers.
- `struct vmci_handle` identifies resources by context and resource ID; helpers include `vmci_make_handle()`, `vmci_handle_is_equal()`, and `vmci_handle_is_invalid()`.
- VMCI success/error enums define protocol return codes for datagrams, queue pairs, access, resources, and internal errors.
- `struct vmci_datagram` is the base routed message header; payload helpers compute payload pointer and aligned size.
- Event structures include `vmci_event_data`, context and queue-pair payloads, and maximum event payload layout.
- Queue pair structures and helpers include `struct vmci_queue_header`, `vmci_q_read_pointer()`, pointer setters/adders, free-space calculation, and ready-byte calculation.
- IOCTL values define the userspace ABI command numbers.

## Control flow
VMCI clients construct handles and datagrams targeting reserved or allocated resources. Doorbell, event, resource query, and queue pair operations are specialized datagrams. Queue pair users maintain producer tail and consumer head pointers, wrapping within queue size and reserving one byte to distinguish full from empty.

## Dependencies
The header depends on atomics and bit macros, plus implicit kernel integer/page-size definitions. It uses `READ_ONCE()` and `WRITE_ONCE()` semantics for shared queue pointers and assumes VMCI device or peer updates may race with CPU reads.

## Integration points
The API header, VMCI PCI/platform driver, VMCI userspace ioctl handling, VMCI event dispatcher, doorbell subsystem, queue pair implementation, and VMCI vsock integration all share these definitions. The IOCTL numbers form a userspace ABI.

## Risks
The queue pointer helpers explicitly note big-endian concerns and use `unsigned long` accesses to avoid problematic 64-bit atomics on 32-bit x86. Incorrect queue-size validation can report corrupt free/ready counts. IOCTL and structure layout changes are ABI-sensitive. Datagram queue limits guard against memory pressure and DoS; bypassing them would be risky.

## Test/build signals
Build across 32-bit/64-bit and endian-sensitive configurations where VMCI is supported. Runtime signals include resource queries, DMA datagram capability paths, doorbell link/unlink/notify, event delivery, queue pair wraparound tests, and userspace ioctl compatibility.
