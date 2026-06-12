# Research: sources/linux/drivers/misc/vmw_vmci/vmci_doorbell.c

## Purpose
`vmci_doorbell.c` implements VMCI doorbell endpoints: lightweight notification resources that can be created by host or guest clients, linked to hypervisor notification bitmap indices for guest operation, and fired either directly or through delayed work.

## Important APIs/Data Structures
- `struct dbell_entry` embeds `struct vmci_resource`, stores hash-table node, callback, client data, bitmap index, privilege flags, delayed flag, and guest-active state.
- `struct dbell_index_table` maps notification bitmap indices to active doorbell entries using a hash table protected by `spin_lock_bh()`.
- `vmci_doorbell_create()` and `vmci_doorbell_destroy()` are exported create/destroy APIs.
- `vmci_dbell_host_context_notify()` fires a host doorbell callback.
- `vmci_dbell_register_notification_bitmap()` tells the hypervisor/device where the guest notification bitmap lives.
- `vmci_dbell_scan_notification_entries()` scans bitmap bits and fires matching entries.
- `vmci_dbell_get_priv_flags()` returns privilege flags for host or guest doorbell endpoints.

## Control Flow
Creation validates flags, callback, privilege flags, and requested handle. If no handle is supplied, it uses the current context and asks the resource layer to allocate a resource ID. It registers the resource, and when the guest personality is active it allocates a bitmap index, sends a doorbell-link datagram to the hypervisor, and marks the entry active.

Notification bitmap handling starts when `vmci_guest.c` receives a notification interrupt and calls `vmci_dbell_scan_notification_entries()`. The scanner clears set bits and calls `dbell_fire_entries()`, which walks the index bucket and either invokes callbacks inline or schedules delayed work with a held resource reference.

Destroy looks up the resource, removes any bitmap-table entry, sends a doorbell-unlink datagram when needed, removes the resource from the global table, and frees the entry. Host context notification looks up the resource and invokes/schedules its callback similarly.

## Dependencies
This file depends on VMCI defs/API, Linux hash/list/spinlock/workqueue/module primitives, `vmci_datagram` for link/unlink and bitmap registration messages, `vmci_resource` for endpoint lifetime, `vmci_driver` for guest/host state, and `vmci_route` indirectly through caller paths.

## Integration Points
- `vmci_context.c` routes pending doorbell notifications to VM contexts and calls `vmci_dbell_host_context_notify()` for host endpoints.
- `vmci_guest.c` registers the notification bitmap and calls bitmap scanning from interrupt handlers.
- `/dev/vmci` host ioctls in `vmci_host.c` create, destroy, and notify guest-owned doorbells through context APIs.
- External VMCI clients use exported `vmci_doorbell_create()` and `vmci_doorbell_destroy()`.

## Risks
- Callback execution can occur under the index-table spinlock for non-delayed callbacks; such callbacks must not sleep or reenter unsafe paths.
- Doorbell bitmap index allocation intentionally permits sharing/round-robin behavior when indices are exhausted, so callbacks must tolerate coalesced notification behavior.
- Destroy frees `dbell_entry` after resource removal; delayed work relies on resource references to avoid use-after-free, so reference handling is critical.
- Hypervisor unlink failures are treated as non-fatal in some hibernation/restore cases, which can hide state inconsistencies.
- Privilege checks are split between this file and `vmci_context.c`; both must remain consistent.

## Test/Build Signals
- Build validates exported symbol declarations and notification bitmap structures.
- Runtime tests should cover create/destroy with explicit and invalid handles, guest bitmap registration, notification interrupt scanning, delayed callback scheduling, host-context notification, and hibernation-like unlink failure tolerance.
