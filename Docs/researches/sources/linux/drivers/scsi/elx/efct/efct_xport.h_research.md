# Research: sources/linux/drivers/scsi/elx/efct/efct_xport.h

## Purpose
Defines the EFCT transport-layer interface between the Broadcom FC driver core, the SCSI FC transport class, and libefc discovery/node objects. It is a declaration-only header for transport control/status operations, link/host/FCP statistics, remote-port private data, and lifecycle entry points for allocating, attaching, initializing, detaching, and freeing an `efct_xport`.

## Important APIs/Data Structures
- `enum efct_xport_ctrl` names imperative control commands: port online/offline, shutdown, post node event, and requested WWNN/WWPN setters.
- `enum efct_xport_status` names query commands: port/config status, link speed/support, link statistics/reset, and quiesce status.
- `struct efct_xport_link_stats`, `struct efct_xport_host_stats`, and `struct efct_xport_fcp_stats` collect transport, link, host, and FCP counters exposed through transport status paths.
- `union efct_xport_stats_u` carries either a scalar value or the paired asynchronous host/link statistics object with a `completion`.
- `struct efct_xport` owns requested primary-port names, node pointer array, IO pool/pending lists, IO counters, configured link state, statistics timer, and cached stats.
- `struct efct_rport_data` binds a SCSI remote port object back to a libefc `struct efc_node`.
- Public entry points: `efct_xport_alloc`, `efct_xport_attach`, `efct_xport_initialize`, `efct_xport_detach`, `efct_xport_control`, `efct_xport_status`, `efct_xport_free`, and FC transport attach/release helpers.

## Control Flow
This header does not implement behavior. Callers allocate and initialize an `efct_xport`, issue control/status commands through enum-dispatched varargs functions, and later detach/free it. IOs that cannot immediately obtain hardware resources are tracked on `io_pending_list` under `io_pending_lock`; statistics are refreshed through `stats_timer` and returned through `efct_xport_status`.

## Dependencies
Depends on kernel primitives (`atomic_t`, `spinlock_t`, `timer_list`, `list_head`, `completion`), SCSI transport templates, and opaque local driver types (`struct efct`, `struct efct_io_pool`, `struct efc_node`). It integrates with libefc by storing `efc_node` references in both the node array and remote-port private data.

## Integration Points
The requested WWPN/WWNN fields align with `struct efc` request fields in `efclib.h` and the nport/domain allocation paths in `efc_domain.c` and `efc_nport.c`. The `EFCT_XPORT_POST_NODE_EVENT` control command is the likely bridge from upper transport events into the node state machines declared in `efc_node.h` and implemented in `efc_device.c`/`efc_fabric.c`.

## Risks
The varargs `efct_xport_control`/`efct_xport_status` interface relies on callers passing command-appropriate argument types; mismatches will not be caught by the compiler. Several counters are atomic, but list ownership still depends on the documented lock discipline. Statistics requests involve asynchronous completion state and need careful lifetime handling around detach/free.

## Test/Build Signals
This header should compile only in contexts that already include the kernel list, timer, atomic, completion, and SCSI transport definitions. Useful validation is a driver build that exercises transport-class registration and link statistics queries, plus runtime checks for port online/offline, shutdown, and pending IO draining.
