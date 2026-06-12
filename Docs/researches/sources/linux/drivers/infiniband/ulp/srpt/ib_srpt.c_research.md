# Research: sources/linux/drivers/infiniband/ulp/srpt/ib_srpt.c

## Purpose
This file implements the Linux SRP target driver. It registers an RDMA client, exposes target ports through the target-core fabric configfs interface, answers InfiniBand Device Management discovery MADs, accepts SRP login requests through IB/CM or RDMA/CM, maps SRP commands into LIO target-core commands, performs RDMA data transfers, sends SRP responses, and tears down sessions and RDMA resources.

## Important APIs/Data Structures
Global state includes `srpt_service_guid`, `srpt_dev_list`, `srpt_memory_caches`, module parameters `srp_max_req_size` and `srpt_srq_size`, plus RDMA/CM listen state `rdma_cm_port` and `rdma_cm_id`.

Important entry points are `srpt_init_module()`, `srpt_cleanup_module()`, `srpt_add_one()`, `srpt_remove_one()`, `srpt_cm_handler()`, `srpt_rdma_cm_handler()`, `srpt_mad_recv_handler()`, `srpt_cm_req_recv()`, `srpt_handle_cmd()`, `srpt_handle_tsk_mgmt()`, `srpt_write_pending()`, `srpt_queue_response()`, `srpt_release_cmd()`, and configfs callbacks such as `srpt_make_tport()`, `srpt_make_tpg()`, and `srpt_enable_tpg()`.

The target-core fabric registration is `srpt_template`. It supplies callbacks for fabric naming, TPG creation, ACL parsing, command release, write-pending RDMA reads, queueing data/status/task-management responses, aborted tasks, and session close. RDMA object lifetimes revolve around `struct srpt_device`, `struct srpt_port`, `struct srpt_nexus`, `struct srpt_rdma_ch`, `struct srpt_recv_ioctx`, and `struct srpt_send_ioctx`.

## Control Flow
Initialization validates module parameter ranges, registers the SRPT target fabric template, and then registers the IB client. Device addition allocates an SRPT device wrapper, protection domain, optional shared receive queue, IB/CM listener, per-port state, management MAD agents, and an IB async event handler.

Port discovery happens through management MADs. `srpt_mad_recv_handler()` creates a response MAD and dispatches GET attributes to helpers that fill ClassPortInfo, IOUnitInfo, IOControllerProfile, or ServiceEntries using `ib_dm_mad.h` layouts.

Login requests arrive through `srpt_cm_handler()` or `srpt_rdma_cm_handler()` and converge in `srpt_cm_req_recv()`. The function validates requested IU length, enabled state, target port identifier, and resources; creates or finds an I_T nexus; allocates a channel, QP, I/O rings, caches, and target-core session; handles single-channel relogin semantics; sends `SRP_LOGIN_RSP`; and moves the channel to live when RTU or RDMA established events arrive.

Receive completions call `srpt_recv_done()`, which decrements request credits and invokes `srpt_handle_new_iu()`. SRP_CMD requests allocate a send context, parse data descriptors with `srpt_get_desc_tbl()`, initialize a target-core command, and submit it. Write commands trigger `srpt_write_pending()`, which posts RDMA READ work requests unless immediate data is already present. Read commands and status responses go through `srpt_queue_response()`, which may prepend RDMA WRITE work requests before the final SRP_RSP send.

Disconnect and teardown use monotonic channel states, DREQ/DREP or RDMA disconnect, QP error transition, zero-length write draining, `release_work`, target session stop/wait/remove, CM ID destruction, QP/CQ/cache/ring freeing, and RCU/kref cleanup.

## Dependencies
This file depends on RDMA verbs, IB CM, RDMA CM, IB MAD handling, RDMA read/write helpers, SCSI SRP protocol definitions, and LIO target-core fabric APIs. It includes `ib_srpt.h`, which in turn includes `ib_dm_mad.h`.

## Integration Points
External integration points include the target-core configfs fabric named `srpt`, fabric discovery attribute `rdma_cm_port`, WWN names derived from port GUID/GID, TPG attributes `srp_max_rdma_size`, `srp_max_rsp_size`, `srp_sq_size`, and `use_srq`, and node ACL names parsed as GUIDs, SRP initiator port IDs, or IP addresses.

The RDMA core invokes add/remove callbacks, async event handlers, CM callbacks, CQ completions, and MAD callbacks. Target core invokes write-pending, queue-response, release, abort, and session-close callbacks. SRP initiators interact through Device Management MADs, SRP login private data, SRP_CMD/SRP_TSK_MGMT IUs, and credit fields in SRP_RSP.

## Risks
The major risks are concurrency and lifetime issues across CM callbacks, CQ completions, configfs teardown, target-core session shutdown, RCU nexus lists, and kref-managed channels. Channel state transitions are intentionally monotonic; violating that model can double-free resources or leave sessions stuck. Immediate data depends on strict alignment and request-size checks. SRQ toggling logs out initiators and reallocates receive resources, so it must remain serialized by device and port mutexes. Discovery and login use a global service GUID, which can change target identity if not configured and the first HCA changes.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_INFINIBAND_SRPT`, availability of target-core and RDMA APIs, and `BUILD_BUG_ON()` checks for MAD payload offset. Runtime signals include creation of `srpt` target-core configfs entries, successful MAD discovery, accepted or rejected SRP logins with reason codes, live channel transitions, SCSI command execution through target core, response completions, RDMA/CM port binding, and clean session removal during TPG disable or device removal.
