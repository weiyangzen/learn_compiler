# Research: sources/linux/include/linux/vmw_vmci_api.h

## Purpose
This header declares the public in-kernel VMware VMCI API. It lets clients create datagram handles, send datagrams, manage doorbells, subscribe to events, query context ownership, register vsock callbacks, and allocate/use queue pairs.

## Important APIs/data structures
- `VMCI_KERNEL_API_VERSION` identifies the exported kernel API version.
- Callback types include `vmci_device_shutdown_fn` and `vmci_vsock_cb`.
- Datagram APIs: `vmci_datagram_create_handle()`, privileged variant, destroy, and send.
- Doorbell APIs: `vmci_doorbell_create()` and `vmci_doorbell_destroy()`.
- Event APIs: `vmci_event_subscribe()` and `vmci_event_unsubscribe()`.
- Queue pair APIs: `vmci_qpair_alloc()`, detach, producer/consumer index queries, free/ready byte queries, and vectored enqueue/dequeue/peek operations.

## Control flow
Clients create VMCI resources using handles defined in `vmw_vmci_defs.h`, then use datagrams, doorbells, events, or queue pairs depending on transport needs. Queue pair users allocate a pair against a peer context and move data through producer/consumer rings using the enquev/dequev/peekv calls. Event subscribers receive callbacks associated with a subscription ID.

## Dependencies
The header includes UID/GID types and `vmw_vmci_defs.h`, which supplies handles, datagram structures, callbacks, queue pair opaque types, flags, and error codes. It forward-declares `struct msghdr` for vectored queue I/O.

## Integration points
VMCI core drivers, VMware guest/host communication clients, and VMCI-backed vsock transports use this API. `vmci_register_vsock_callback()` is the explicit integration point with vsock host/guest state notification.

## Risks
Resource handles and subscription IDs require strict lifetime management. Queue pair calls return signed sizes and VMCI-specific negative errors; callers must not assume Linux errno values unless translated. Privilege flags and context ownership checks are security-sensitive.

## Test/build signals
Build with VMware VMCI and VMCI-vsock consumers enabled. Runtime signals include creating/destroying datagram handles, doorbell notification delivery, event subscription callbacks, queue pair data transfer, and correct behavior across context owner/privilege checks.
