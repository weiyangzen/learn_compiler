# Research: sources/linux/drivers/infiniband/ulp/iser/iscsi_iser.c

## Purpose

`iscsi_iser.c` is the libiscsi-facing entry point for the iSER initiator datamover. It registers the `iser` iSCSI transport, creates and tears down SCSI hosts, sessions, connections, and endpoints, validates negotiated iSCSI parameters that iSER does not support, and bridges libiscsi task callbacks into the lower iSER RDMA send/receive helpers.

## Important APIs/Data Structures

- Module parameters: `debug_level`, `max_lun`, `max_sectors`, `always_register`, and `pi_enable` tune logging, host limits, memory registration policy, and T10-PI offload exposure.
- Global state: `struct iser_global ig` owns device and connection lists plus the TX descriptor cache shared with other iSER source files.
- `iscsi_iser_transport` exports libiscsi callbacks for session/connection lifecycle, task allocation/transmit/cleanup, endpoint connect/poll/disconnect, stats, parameter handling, and protection checking.
- `iscsi_iser_sht` is the SCSI host template using libiscsi queueing and error handlers.
- Key local callbacks include `iscsi_iser_session_create()`, `iscsi_iser_conn_bind()`, `iscsi_iser_ep_connect()`, `iscsi_iser_task_xmit()`, and `iscsi_iser_recv()`.

## Control Flow

Module init creates the descriptor cache, initializes global lists and mutexes, creates the release workqueue, and registers the iSCSI transport. Endpoint connection allocates an `iscsi_endpoint` and standalone `struct iser_conn`, initializes it, then calls `iser_connect()` to drive RDMA CM setup. Session creation allocates a SCSI host, derives queue depth, SG table size, max sectors, PI capabilities, and virt boundary constraints from the bound endpoint/device, then calls `iscsi_session_setup()`.

Connection binding verifies the user-provided endpoint handle, checks that the `iser_conn` is still `ISER_CONN_UP`, allocates RX/login/fastreg descriptors, and swaps `conn->dd_data` from libiscsi private data to the iSER connection. Task init maps the task header into DMA and initializes per-command RDMA state. Task transmit sends management tasks through `iser_send_control()`, sends SCSI commands through `iser_send_command()`, and follows with unsolicited Data-Out PDUs via `iser_send_data_out()` when needed. Receive completions arrive from lower iSER code through `iscsi_iser_recv()`, which validates data length and completes the PDU through libiscsi.

Connection stop and endpoint disconnect both terminate RDMA state with `iser_conn_terminate()`. If the iSCSI connection is still bound, endpoint disconnect defers resource release to `release_wq`; otherwise it releases the connection immediately.

## Dependencies

This file depends on libiscsi, SCSI host APIs, iSCSI transport class APIs, RDMA/iSER internals declared in `iscsi_iser.h`, and lower helper implementations in `iser_initiator.c`, `iser_memory.c`, and `iser_verbs.c`. It also relies on kernel workqueues, module parameters, completions, and DMA-safe descriptor ownership.

## Integration Points

- Upward integration: SCSI midlayer and libiscsi through `iscsi_iser_sht` and `iscsi_iser_transport`.
- Downward integration: RDMA connection lifecycle via `iser_connect()`, `iser_conn_terminate()`, and `iser_conn_release()`; PDU transmit and task cleanup via `iser_send_*()` and `iser_task_rdma_*()`.
- Userspace integration: open-iscsi passes endpoint handles and negotiates iSCSI parameters exposed by the transport.
- PI integration: exposes SCSI DIF/DIX capabilities when the RDMA device supports integrity handover and `pi_enable` is set.

## Risks

- `conn->dd_data` changes meaning after bind, so lifecycle code must avoid using the wrong private object before or after binding.
- Endpoint handles come from userspace and must remain validated against `iscsi_lookup_endpoint()`.
- Teardown races with RDMA device removal are handled by state locks and deferred release; missing a lock can lead to freed RDMA device dereferences.
- Parameter validation rejects digests and markers because iSER requires those features to negotiate to none/no.
- The task cleanup path skips DMA unmap if the device was removed, which avoids use-after-free but makes teardown correctness depend on RDMA removal cleanup.

## Test/Build Signals

- Built when the iSER initiator object set is selected by the surrounding kernel build; this file supplies `module_init(iser_init)` and `module_exit(iser_exit)`.
- Compile coverage requires libiscsi, SCSI transport, and RDMA headers used by `iscsi_iser.h`.
- Runtime signals include successful `iscsi_register_transport()`, endpoint connect/poll reaching `ISER_CONN_UP`, session creation with expected `sg_tablesize` and `max_sectors`, and clean module exit without remaining entries in `ig.connlist`.
