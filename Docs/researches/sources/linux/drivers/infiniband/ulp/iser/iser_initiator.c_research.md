# Research: sources/linux/drivers/infiniband/ulp/iser/iser_initiator.c

## Purpose

`iser_initiator.c` implements the iSER initiator data path above RDMA verbs. It prepares SCSI read/write command metadata, allocates and posts login/RX buffers, sends iSCSI command/control/Data-Out PDUs, processes login and task receive completions, handles remote invalidation, and finalizes per-task RDMA mappings.

## Important APIs/Data Structures

- Exported functions include `iser_alloc_rx_descriptors()`, `iser_free_rx_descriptors()`, `iser_send_command()`, `iser_send_data_out()`, `iser_send_control()`, completion callbacks (`iser_login_rsp()`, `iser_task_rsp()`, `iser_cmd_comp()`, `iser_ctrl_comp()`, `iser_dataout_comp()`), and task RDMA init/finalize helpers.
- `iser_prepare_read_cmd()` and `iser_prepare_write_cmd()` configure iSER read/write steering tags and virtual addresses from `struct iser_mem_reg`.
- `iser_create_send_desc()` resets the iSER header, selects descriptor type, and binds the completion callback.
- Login state is stored in `struct iser_login_desc`; normal receives use the per-connection `struct iser_rx_desc` array.

## Control Flow

For SCSI reads, the file maps task data for DMA-from-device, registers it, and sets `ISER_RSV`, `read_stag`, and `read_va` in the iSER header. For writes, it maps DMA-to-device, registers memory, sets `ISER_WSV` and remote write fields when the target must pull remaining data, and optionally adds immediate data as a second SGE.

`iser_send_command()` creates a command descriptor, populates data/protection buffers from the SCSI command, prepares read/write RDMA metadata, marks the task started, and posts the send. `iser_send_data_out()` allocates a cache-backed TX descriptor for each unsolicited Data-Out PDU, validates offset/length against the registered output buffer, and posts it. `iser_send_control()` handles management/login PDUs, copies login payloads into the mapped login request buffer, posts login receive buffers, optionally posts the normal RX pool after final login, then sends the control PDU.

Receive completions sync DMA to CPU, parse the iSCSI header and payload, check remote invalidation when present, call `iscsi_iser_recv()`, sync DMA back to device, and repost the RX descriptor. Login completion has special handling for full-feature transition: non-discovery sessions post the first normal RX descriptor after the final login response.

Task finalization unregisters any registered read/write memory and unmaps DMA buffers for active directions.

## Dependencies

This file depends on `iscsi_iser.h` for all iSER structures and prototypes, on `iser_memory.c` for DMA mapping and memory registration helpers, on `iser_verbs.c` for `iser_post_send()`, `iser_post_recvl()`, `iser_post_recvm()`, and error completions, and on libiscsi helpers for task/PDU preparation and receive completion.

## Integration Points

- Called by `iscsi_iser.c` task transmit, cleanup, and connection bind paths.
- Posts work requests to RDMA QPs through `iser_post_send()` and receive-post helpers.
- Uses `ig.desc_cache` from the module global state for Data-Out descriptors.
- Completes received iSCSI PDUs into libiscsi through `iscsi_iser_recv()`.
- Coordinates negotiated remote invalidation through `iser_conn->snd_w_inv` and MR `need_inval` state.

## Risks

- Error paths after DMA mapping or fast registration must unmap and return descriptors to the pool exactly once.
- Login buffer reuse and normal RX posting differ between discovery and normal sessions; incorrect final-login detection can starve receives or double-post descriptors.
- `iser_ctrl_comp()` derives the owning `iscsi_task` by pointer arithmetic based on libiscsi private layout, which is fragile if allocation layout changes.
- Remote invalidation must match the expected rkey and negotiated mode; unexpected invalidation causes connection failure.
- Data-Out descriptors are allocated with `GFP_ATOMIC`; allocation failures must propagate cleanly to libiscsi retry/recovery.

## Test/Build Signals

- Build validates exported prototypes declared in `iscsi_iser.h` and use of RDMA work completion fields.
- Runtime signals include successful login receive/send completion, RX reposting after normal responses, correct unsolicited Data-Out sequencing, and no descriptor leaks under command errors.
- PI and remote invalidation behavior should be exercised with read/write commands using registered memory and devices that support send-with-invalidate.
