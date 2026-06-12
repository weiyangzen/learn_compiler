# Research: sources/linux/drivers/scsi/elx/libefc/efc_domain.c

## Purpose
Implements domain discovery, allocation, attach, shutdown, and inbound frame dispatch for the libefc FC discovery layer. A domain represents the FC/FCoE fabric or loop container that owns nports and remote nodes.

## Important APIs/Data Structures
- Entry/callback APIs: `efc_domain_cb`, `efc_domain_alloc`, `efc_domain_free`, `efc_register_domain_free_cb`, `efc_domain_attach`, `efc_domain_post_event`.
- Domain states: `__efc_domain_init`, `__efc_domain_wait_alloc`, `__efc_domain_allocated`, `__efc_domain_wait_attach`, `__efc_domain_ready`, `__efc_domain_wait_nports_free`, `__efc_domain_wait_shutdown`, and `__efc_domain_wait_domain_lost`.
- Frame dispatch APIs: `efc_dispatch_frame`, `efc_domain_dispatch_frame`, `efc_node_dispatch_frame`.
- Uses domain fields for pending discovery records, frame hold state, service parameters, xarray lookup, and physical nport.

## Control Flow
Hardware domain events enter `efc_domain_cb`, which serializes on `efc->lock` and posts internal `EFC_EVT_DOMAIN_*` events. On domain found, the code allocates a domain if needed, creates the physical nport, starts hardware nport/domain allocation, handles loop maps, and eventually starts fabric login via a fabric node or attaches directly for private loop. Domain attach completion marks the domain ready, accepts held frames, and notifies nports/nodes. Domain lost sends shutdown to child nports, waits for all children to free, unregisters the domain, and either frees it or reallocates if a new found event arrived during shutdown.

Inbound frames are held while no domain exists or while hold is active. Dispatch resolves destination nport by D_ID, creates a node for new unsolicited exchanges when appropriate, queues frames on held nodes, and routes ELS/CT/FCP/ABTS by FC header fields.

## Dependencies
Depends on `efc_cmds.c` for hardware domain/nport commands, `efc_nport.c` for nport allocation and lookup, `efc_node.c` for node allocation/dispatch, `efc_device.c` for loop device initialization, `efc_fabric.c` for fabric login states, and backend `tt.hw_seq_free`.

## Integration Points
This is the central bridge between hardware discovery callbacks and libefc state machines. The xarray `domain->lookup` maps local FC_IDs to nports, while each nport lookup maps remote S_IDs to nodes. The frame dispatchers feed the node state machines implemented in `efc_device.c` and `efc_fabric.c`.

## Risks
The broad `efc->lock` protects state transitions, but frame holding uses separate pending-frame locks, so ordering must remain consistent. Domain reallocation during shutdown is subtle because an old domain can be marked `req_domain_free` while a new one is allocated. The source snapshot shows duplicated lines near `__efc_domain_allocated` and pending-frame processing; these are build-risk signals.

## Test/Build Signals
Build should validate state declarations and frame-dispatch symbols. Runtime tests should cover domain found/lost races, loop versus fabric topology, held frame replay, invalid D_ID FCP drops, unknown-node ELS creation, domain attach failure, and child nport shutdown completion.
