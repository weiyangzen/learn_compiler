# Research: sources/linux/drivers/scsi/elx/libefc/efclib.h

## Purpose
Defines the central libefc object model, callback table, protocol IO containers, constants, and exported library entry points used by all listed source files.

## Important APIs/Data Structures
- Core constants: service-parameter/name lengths, ELS defaults, timeouts, SCSI callback return values, link status, logging masks, and sequence hold/free return codes.
- Topology and shutdown enums: `enum efc_nport_topology`, `enum efc_node_shutd_rsn`, `enum efc_node_send_ls_acc`.
- State objects: `struct efc_sm_ctx`, `struct efc_domain_record`, and `enum efc_hw_domain_event`.
- Core objects: `struct efc`, `struct efc_domain`, `struct efc_nport`, `struct efc_node`, `struct efc_remote_node`, and `struct efc_vport`.
- IO objects: `struct efc_hw_rq_buffer`, `struct efc_hw_sequence`, `enum efc_disc_io_type`, `struct efc_disc_io`, and ELS/CT parameter unions.
- Backend callback table: `struct libefc_function_template` for nport/node notifications, mailbox submission, ELS/BLS send, and sequence free.

## Control Flow
This header does not run code, but it defines the ownership graph: `efc` owns one active domain, vport specs, pools, callbacks, locks, and pending frames; domains own nports and a local-FC_ID lookup; nports own remote-node lookups; nodes own hardware remote-node state, ELS IO lists, pending frames, service parameters, and state-machine context. External callbacks and hardware completions are represented as events that flow into these objects.

## Dependencies
Includes Linux FC protocol headers, frame helpers, `efc_common.h`, and SLI-4 definitions. It assumes kernel list, xarray, kref, timer, spinlock, mempool, DMA pool, atomic, PCI, and bool/integer types are available.

## Integration Points
Every listed `.c` file depends on these structures. `efc_cmds.c` fills hardware indicators and DMA fields. `efc_domain.c`, `efc_nport.c`, `efc_node.c`, `efc_device.c`, and `efc_fabric.c` manipulate the state contexts and object flags. `efc_els.c` fills `struct efc_disc_io` and calls backend send functions through `tt`.

## Risks
The header is large and central, so field layout changes affect all state machines. Many fields encode state-machine invariants rather than simple data, such as ELS counters, `req_free`, `domain_notify_pend`, `free_req_pending`, and `hold_frames`; updates must be synchronized with event flow. Callback pointers in `tt` are trusted and generally called without null checks.

## Test/Build Signals
Build should cover all users to catch structure/member drift. Runtime validation should initialize `struct efc` through `efcport_init`, register a complete callback table, and exercise domain/nport/node/ELS lifecycles to confirm object ownership and callbacks behave as expected.
