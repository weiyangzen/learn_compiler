# Research: sources/linux/drivers/infiniband/ulp/srpt/ib_srpt.h

## Purpose
This header defines the private protocol constants and object model for the SRPT target driver implemented by `ib_srpt.c`.

## Important APIs/Data Structures
The header declares SRP target-specific protocol constants not provided by `<scsi/srp.h>`, queue and request-size limits, immediate-data limits, default RDMA and response sizes, and the `SRP_SERVICE_NAME_PREFIX` used in Device Management ServiceEntries.

Key types include `enum srpt_command_state`, `enum rdma_ch_state`, `struct srpt_ioctx`, `struct srpt_recv_ioctx`, `struct srpt_rw_ctx`, `struct srpt_send_ioctx`, `struct srpt_rdma_ch`, `struct srpt_nexus`, `struct srpt_port_attrib`, `struct srpt_tpg`, `struct srpt_port_id`, `struct srpt_port`, and `struct srpt_device`.

## Control Flow
This header does not execute code. It defines the states that `ib_srpt.c` uses to move commands from new, data-needed, data-in, response-sent, management, and done states, and channels from connecting to live, disconnecting, draining, and disconnected states. The structures describe the storage used during receive, descriptor parsing, RDMA read/write setup, response building, session association, and device/port registration.

## Dependencies
The header depends on Linux list and wait primitives, RDMA verbs, IB SA, IB CM, RDMA CM, RDMA read/write helpers, SCSI SRP wire definitions, and the local Device Management MAD definitions in `ib_dm_mad.h`.

## Integration Points
`ib_srpt.c` consumes all definitions here. The structures embed RDMA core types (`ib_qp`, `ib_cq`, `ib_srq`, `ib_event_handler`), target-core types (`se_cmd`, `se_session`, `se_portal_group`, `se_wwn`), and SRP protocol buffers. This makes the header the bridge between target-core fabric state and RDMA transport state.

## Risks
State enum changes must remain synchronized with state-transition checks in `ib_srpt.c`. Buffer-size constants constrain login negotiation and DMA buffer allocation; changing them can break immediate data, sense data, or descriptor parsing. Lifetime fields such as `kref`, `rcu`, `closed`, and `freed_channels` are part of teardown correctness and must not be altered casually.

## Test/Build Signals
Compilation of `ib_srpt.c` validates all structure and constant uses. Runtime validation is indirect through successful SRPT target creation, login negotiation, command execution, RDMA transfer, and session teardown.
