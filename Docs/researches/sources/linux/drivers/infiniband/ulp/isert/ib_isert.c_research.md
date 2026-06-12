# Research: sources/linux/drivers/infiniband/ulp/isert/ib_isert.c

## Purpose

`ib_isert.c` implements the iSER target transport for the in-kernel iSCSI target. It listens for RDMA CM connection requests, accepts iSER sessions, handles login PDUs, dispatches iSCSI opcodes, performs RDMA READ/WRITE data movement using `rdma_rw`, posts target responses, supports T10-PI offload, and registers the `IB/iSER` transport with `iscsit`.

## Important APIs/Data Structures

- Module parameters: `debug_level` and `sg_tablesize` control logging and maximum SCSI command SG entries.
- Workqueues: `isert_login_wq`, `isert_comp_wq`, and `isert_release_wq` separate login processing, completion post-processing, and deferred release.
- Device and connection state comes from `struct isert_device`, `struct isert_conn`, `struct isert_np`, `struct isert_cmd`, `struct iser_rx_desc`, and `struct iser_tx_desc` declared in `ib_isert.h`.
- Key transport callbacks are grouped in `iser_target_transport`, including setup/accept/free NP, wait/free connection, login RX/TX, dataout/datain, status, immediate/response queues, abort handling, and protection capability query.
- RDMA data movement uses `rdma_rw_ctx_init()`, `rdma_rw_ctx_signature_init()`, `rdma_rw_ctx_post()`, and their destroy helpers.

## Control Flow

Module init creates workqueues and registers `iser_target_transport`. Network portal setup allocates `struct isert_np`, creates an RDMA CM ID, binds it to the iSCSI portal address, and starts listening. A connect request validates that the portal is enabled, allocates an `isert_conn`, gets or creates an RDMA device, allocates login buffers, negotiates send-with-invalidate and responder depth, creates a CQ/QP, posts login receive, accepts the RDMA connection, and queues the connection on the NP accepted list. Established events move the connection to pending and wake `isert_accept_np()`, which binds it to an `iscsit_conn`.

Login receive completions copy request headers/payload into `iscsi_login`; login transmit builds an iSER/iSCSI response and, on full-feature transition, allocates and posts the normal RX descriptor pool. Normal receive completions parse iSER control flags, extract read/write STAG and VA fields, then dispatch by iSCSI opcode. SCSI commands are handed to target core; immediate and unsolicited data are copied from receive buffers when present.

For target Data-In, the code posts RDMA WRITE toward the initiator and may chain the SCSI response send. For target Data-Out, it posts RDMA READ from the initiator and executes the target command after completion. Response helpers build SCSI, NOP-In, logout, task-management, reject, and text response PDUs, initialize send WRs, repost receive buffers, and post sends. Completion handlers clean DMA mappings, destroy RDMA contexts, complete target state transitions, and release commands.

Teardown drains QPs, stops pending commands, waits for logout and target command counters, schedules release work, drops krefs, releases login/RX descriptors, destroys QP/CM IDs, and drops device references.

## Dependencies

This file depends on Linux modules/workqueues/scatterlists/sockets, RDMA CM and verbs, `rdma/rw.h`, target core, iSCSI target transport APIs, and private definitions in `ib_isert.h`. It also consumes protocol definitions from `<scsi/iser.h>` and target protection metadata.

## Integration Points

- Registers with iSCSI target core as transport name `IB/iSER` and type `ISCSI_INFINIBAND`.
- Exposes RDMA listener setup/accept/free through `iscsit_setup_np`, `iscsit_accept_np`, and `iscsit_free_np`.
- Exchanges iSER private data flags with initiators to negotiate zero-based VA and send-with-invalidate behavior.
- Uses target core command APIs (`target_execute_cmd()`, `transport_generic_free_cmd()`, `transport_generic_request_failure()`) after RDMA data movement.
- PI integration advertises `TARGET_PROT_ALL` when portal attributes and HCA integrity handover support allow it.

## Risks

- Connection state spans RDMA CM callbacks, iSCSI target login threads, completion workqueues, and release work; kref and mutex ordering is critical.
- The NP cleanup path explicitly notes possible hanging accepted/pending connections and performs best-effort list cleanup.
- `isert_get_rx_pdu()` blocks forever on a local completion and appears to rely on RDMA receive callbacks for actual data, so misuse of this callback would stall a thread.
- Immediate/unsolicited Data-Out handling contains FIXME cases for unexpected solicited payloads and non-page-aligned payloads.
- Response posting often does not retry on failure, notably after RDMA WRITE completion when `isert_put_response()` fails.
- T10-PI status checks must happen on both RDMA read and write paths or integrity errors may be lost.

## Test/Build Signals

- Build requires `CONFIG_INFINIBAND_ISERT` dependencies: RDMA address translation, target core, and iSCSI target.
- Runtime signals include successful transport registration, RDMA listen/bind, login completion into full-feature phase, normal RX pool posting, RDMA READ/WRITE completion, and clean module unload after transport unregister.
- Error tests should cover connect rejection, CM unreachable/rejected/device-removal events, QP flush errors, aborted commands, unsolicited data edge cases, and PI error injection.
