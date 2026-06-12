# Research: sources/linux/drivers/misc/vmw_vmci/vmci_datagram.c

## Purpose
`vmci_datagram.c` implements VMCI datagram endpoint creation, destruction, routing dispatch, host callback invocation, guest hypercall sending, and guest-side inbound handler invocation. Datagrams are the message primitive used for VMCI events, device control operations, doorbell setup, queue-pair setup, and general VMCI clients.

## Important APIs/Data Structures
- `struct datagram_entry` embeds `struct vmci_resource` and stores callback, client data, delayed-callback flag, endpoint flags, and privilege flags.
- `struct delayed_datagram_info` packages a copied datagram with a `work_struct` for delayed callback execution.
- `vmci_datagram_create_handle_priv()` and `vmci_datagram_create_handle()` create host datagram endpoints and export symbols.
- `vmci_datagram_destroy_handle()` removes a datagram endpoint resource and frees it.
- `vmci_datagram_dispatch()` is the central routing entry point for datagram send paths.
- `vmci_datagram_invoke_guest_handler()` dispatches inbound guest datagrams to registered local handlers.
- `vmci_datagram_send()` exports a simple send API for external clients.

## Control Flow
Endpoint creation validates flags, resolves the current context unless `ANYCID` is requested, allocates `datagram_entry`, and registers it in the shared VMCI resource table. Destroy looks up the resource, drops a lookup reference, removes it from the resource table, and frees the entry.

Dispatch first validates datagram size, asks `vmci_route()` whether the datagram should be handled as host or guest, and then calls either `dg_dispatch_as_host()` or `dg_dispatch_as_guest()`. Host dispatch verifies that the sender context owns the source handle, gets source privileges, rejects host-to-hypervisor delivery, handles hypervisor event datagrams specially, invokes host endpoint callbacks, or copies/enqueues datagrams into VM contexts. Guest dispatch verifies the source resource exists, sends through `vmci_send_datagram()`, and releases the resource reference.

Host-to-host callbacks always run delayed, and endpoints can also request delayed dispatch explicitly. Delayed dispatch copies the datagram payload into work memory, schedules work, invokes the callback later, releases the endpoint resource, updates the delayed host queue count if applicable, and frees the work object.

## Dependencies
This file depends on VMCI public defs/API, Linux workqueue/slab/module primitives, `vmci_resource` for endpoint lookup/lifetime, `vmci_context` for VM delivery/access policy, `vmci_driver` for guest sends/current CID, `vmci_event` for event datagrams, and `vmci_route` for route selection.

## Integration Points
- `vmci_host.c` calls `vmci_datagram_dispatch()` for `IOCTL_VMCI_DATAGRAM_SEND`.
- `vmci_guest.c` calls `vmci_datagram_invoke_guest_handler()` for inbound device datagrams.
- `vmci_context.c` accepts copied datagrams through `vmci_ctx_enqueue_datagram()`.
- `vmci_event.c`, `vmci_doorbell.c`, and `vmci_queue_pair.c` rely on datagrams for event and control traffic.
- External VMCI clients use exported create/destroy/send symbols.

## Risks
- Delayed host queue accounting uses an atomic upper bound; off-by-one or failed-schedule handling can throttle or leak references.
- Callback execution context differs by flags and route; callers must not assume sleeping is safe unless delayed callbacks are requested.
- Privilege checks depend on correct source context and resource lookup; bypassing `vmci_datagram_dispatch()` would skip policy.
- Datagrams enqueued to VM contexts are copied and later freed by context dequeue/cleanup, so ownership transfer must remain exact.
- Size validation depends on `VMCI_DG_SIZE()` and `payload_size`; malformed userspace datagrams are rejected in host ioctl and here.

## Test/Build Signals
- Build should verify exported API declarations from `<linux/vmw_vmci_api.h>` remain compatible.
- Runtime tests should cover host-local callbacks, delayed callbacks, guest send path, event dispatch, oversized datagrams, invalid resources, restricted/trusted access denials, and queue-full behavior.
