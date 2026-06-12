# Research: sources/linux/drivers/xen/xenbus/xenbus_client.c

## Purpose
`xenbus_client.c` provides the public helper API used by Xen frontend and backend drivers. It manages Xenbus state transitions, error reporting, Xenstore watches, shared ring allocation/mapping/unmapping, event-channel allocation, and driver-state reads.

## Important APIs and Data Structures
- Watch helpers: `xenbus_watch_path()` and `xenbus_watch_pathfmt()`.
- State/error helpers: `xenbus_switch_state()`, `xenbus_frontend_closed()`, `xenbus_dev_error()`, `xenbus_dev_fatal()`, `xenbus_strstate()`, and `xenbus_read_driver_state()`.
- Ring helpers: `xenbus_setup_ring()`, `xenbus_teardown_ring()`, `xenbus_map_ring_valloc()`, and `xenbus_unmap_ring_vfree()`.
- Event helpers: `xenbus_alloc_evtchn()` and `xenbus_free_evtchn()`.
- `struct xenbus_map_node`, `struct map_ring_valloc`, and `struct xenbus_ring_ops` track mapped grant pages for PV and HVM implementations.
- `xenbus_ring_ops_init()` selects PV or HVM ring mapping operations.

## Control Flow
Watch helpers populate a `xenbus_watch` and register it, switching the device fatal on failure. `xenbus_switch_state()` starts a Xenstore transaction, reads current state, avoids unnecessary writes, writes the new state, retries on `-EAGAIN`, and updates the cached `dev->state` unless the node vanished. Fatal errors write an `error/<nodename>/error` node and switch to `Closing`.

Ring setup for local sharing allocates zeroed pages and grant references to the peer. Ring mapping for imported rings allocates a tracking node, dispatches to PV or HVM ops, maps grant references, stores handles in `xenbus_valloc_pages`, and returns a virtual address. Unmap looks up the node by virtual address, unmaps grant handles, frees VM area or unpopulated pages, and reports leaks/errors. HVM uses unpopulated pages plus `vmap`; PV uses a VM area and PTE-based grant mapping.

## Dependencies
This file depends on Xen grant table APIs, Xen event-channel hypercalls, Xen page/balloon helpers, Xen feature/domain checks, Linux vmalloc/MM helpers, and Xenbus/Xenstore store APIs.

## Integration Points
Device drivers such as xen-pciback and xen-scsiback call ring mapping, state, watch, and error helpers. Xenbus probe files rely on `xenbus_read_driver_state()` and state helpers. The selected ring ops are initialized by `xenbus_probe.c` during core Xenbus init.

## Risks
Grant mapping failure can leak VM areas or unpopulated pages when Xen cannot unmap successfully; the code logs explicit leak warnings. State switching avoids caller transactions and relies on cached `dev->state`, so stale state or vanished nodes can affect behavior. The ring mapping tracker is global and protected by `xenbus_valloc_lock`; missing unmap calls leave nodes and grant handles behind.

## Test and Build Signals
Build coverage varies with `CONFIG_XEN_PV`. Runtime signals include successful state writes without watch storms, correct `/local/domain/.../error` messages on fatal paths, event channel hypercall success, grant map/unmap success for both PV and HVM domains, and no `can't find mapped virtual address` errors during driver disconnect.
