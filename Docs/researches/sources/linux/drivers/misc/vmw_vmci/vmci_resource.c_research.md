# Research: sources/linux/drivers/misc/vmw_vmci/vmci_resource.c

## Purpose
`vmci_resource.c` implements a shared handle-to-resource registry for VMCI datagrams, doorbells, and queue pairs. It provides unique resource ID allocation, RCU-protected lookup, reference counting, removal synchronization, and handle access.

## Important APIs/Data Structures
- `struct vmci_hash_table` contains a spinlock and hash buckets for `struct vmci_resource` nodes.
- `vmci_resource_add()` initializes and inserts a resource, allocating a free resource ID if the handle resource ID is invalid.
- `vmci_resource_remove()` removes a resource from the hash table, waits for RCU readers and outstanding references, and synchronizes with resource release completion.
- `vmci_resource_by_handle()` looks up and references a resource by handle and type.
- `vmci_resource_get()` and `vmci_resource_put()` manage `kref` lifetime.
- `vmci_resource_handle()` returns the registered handle.

## Control Flow
Resource add takes the global table lock, resolves an invalid resource ID by scanning for an unused ID of the requested type/context, rejects duplicates, initializes the resource node/kref/completion, and inserts with RCU hlist primitives. Lookup hashes by resource ID and matches type, resource ID, and compatible context IDs, including wildcard invalid contexts.

Removal locks the table, finds and unlinks the exact resource/type, unlocks, waits for an RCU grace period, drops the registry reference, and waits for the completion signaled by the final `kref` release. The release callback warns if the resource was not unlinked and completes the removal waiter.

## Dependencies
This file depends on VMCI definitions, Linux hash/types/RCU hlist/completion primitives, `vmci_resource.h`, and `vmci_driver.h`.

## Integration Points
- `vmci_datagram.c` registers datagram endpoints and looks them up for dispatch.
- `vmci_doorbell.c` registers doorbell endpoints and uses resource references for delayed callbacks.
- `vmci_queue_pair.c` registers guest and host queue-pair resources.
- Context cleanup and host ioctl paths indirectly rely on removal waiting before freeing container objects.

## Risks
- Hashing only uses resource ID, so many resources sharing IDs across contexts/types can collide; correctness relies on full match checks under RCU.
- Removal waits for all references; leaked references can block destroy paths.
- `vmci_resource_lookup()` is called while holding the table lock in add and also under RCU in public lookup; future changes must preserve safe traversal.
- Wildcard matching with `VMCI_INVALID_ID` is intentional for ANYCID-style handles but can surprise callers expecting strict context matching.

## Test/Build Signals
- Build should cover all resource users.
- Tests should cover duplicate add rejection, automatic ID allocation, ANYCID lookup behavior, concurrent lookup/remove with delayed callback references, and final completion on resource removal.
