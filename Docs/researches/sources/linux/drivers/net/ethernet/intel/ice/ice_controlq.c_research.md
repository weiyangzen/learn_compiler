# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_controlq.c

## Purpose

`ice_controlq.c` implements the Intel ICE driver control queue runtime: AdminQ, mailbox queue, and sideband queue creation, initialization, shutdown, synchronous command submission, receive-event cleanup, and command/debug descriptor helpers. It is the low-level path used by higher driver modules to send Admin Queue commands to firmware and receive asynchronous firmware events.

## Important APIs and Data Structures

- Public queue lifecycle APIs: `ice_create_all_ctrlq()`, `ice_init_all_ctrlq()`, `ice_shutdown_all_ctrlq()`, and `ice_destroy_all_ctrlq()`.
- Public command/event APIs: `ice_sq_send_cmd()`, `ice_clean_rq_elem()`, `ice_fill_dflt_direct_cmd_desc()`, `ice_check_sq_alive()`, `ice_is_sbq_supported()`, and `ice_get_sbq()`.
- Core data structures come from `ice_controlq.h`: `struct ice_ctl_q_info`, `struct ice_ctl_q_ring`, `struct ice_sq_cd`, and `struct ice_rq_event_info`.
- `ICE_CQ_INIT_REGS()` binds a queue instance to the correct PF register set for AdminQ, mailbox, or sideband queues.
- `ICE_FREE_CQ_BUFS()` releases coherent DMA command/event buffers associated with send or receive rings.

## Control Flow

Initialization starts in `ice_create_all_ctrlq()`, which initializes queue mutexes and calls `ice_init_all_ctrlq()`. `ice_init_all_ctrlq()` initializes AdminQ first, verifies firmware/API compatibility through `ice_init_check_adminq()`, retries AdminQ setup on critical firmware errors, optionally initializes SBQ when supported, and finally initializes mailbox queue. Per-queue setup uses `ice_init_ctrlq()`, which selects registers, initializes SQ with `ice_init_sq()`, then RQ with `ice_init_rq()`.

Send commands enter `ice_sq_send_cmd()`. The function rejects commands during reset, serializes with `sq_lock`, validates queue state and indirect buffer parameters, reclaims completed descriptors with `ice_clean_sq()`, copies the descriptor and optional buffer into DMA memory, rings the SQ tail, polls hardware head with `ice_sq_done()`, copies descriptor/writeback data back to the caller, records firmware return status, and reports timeout or critical queue errors.

Receive events are consumed with `ice_clean_rq_elem()`. It locks `rq_lock`, compares hardware head against `next_to_clean`, copies the descriptor and bounded event payload into the caller buffer, restores the descriptor to its pre-posted DMA buffer state, advances tail and ring indices, and optionally reports pending event count.

Shutdown flows through `ice_shutdown_all_ctrlq()` and per-queue `ice_shutdown_ctrlq()`. AdminQ shutdown can issue `ice_aq_q_shutdown()` before ring teardown. SQ/RQ shutdown clears registers, zeros counts, and frees DMA buffers and rings.

## Dependencies

- Includes `ice_common.h`, which supplies hardware register access (`rd32`, `wr32`, `ice_flush`), AdminQ helpers such as `ice_aq_send_cmd` call wrappers elsewhere, debug helpers, firmware version query, and hardware structs.
- Uses Linux DMA managed allocation (`dmam_alloc_coherent`, `dmam_free_coherent`) and device-managed metadata allocation (`devm_kcalloc`, `devm_kfree`).
- Depends on `libie_aq_desc` descriptor layout and `LIBIE_AQ_FLAG_*`/`LIBIE_AQ_RC_*` firmware status constants.
- Uses firmware/PF register definitions such as `PF_FW_*`, `PF_MBX_*`, and `PF_SB_*`.

## Integration Points

- Firmware command wrappers in DCB, DDP, LLDP, scheduler, and other ICE modules ultimately depend on this file through `ice_aq_send_cmd()`/`ice_sq_send_cmd()` and descriptor initialization.
- AdminQ receive events, including LLDP MIB changes, are surfaced via `ice_clean_rq_elem()`.
- SBQ selection via `ice_get_sbq()` lets sideband-aware callers use SBQ on generic MAC devices and fall back to AdminQ otherwise.
- Driver load/unload and reset paths use the lifecycle APIs to bring queues up or down.

## Risks

- Queue register programming and descriptor ring arithmetic are hardware-sensitive; wrong masks, counts, or tail/head updates can wedge firmware communication.
- `ice_sq_send_cmd()` is synchronous and protected by a mutex; long firmware timeouts can serialize callers for up to the configured command timeout.
- Indirect command buffer length checks protect DMA buffers, but callers still must pass descriptors and buffers matching firmware opcode semantics.
- Firmware API version policy blocks newer major API versions and only warns for minor version drift; compatibility behavior depends on accurate `mac_type`.
- RQ event payload copy is bounded by caller buffer length, so callers must inspect `msg_len` and descriptor data if full payloads are required.

## Test and Build Signals

- Build coverage requires this file with `ice_common.h`, `ice_controlq.h`, register definitions, and `libie` AQ descriptor definitions.
- Runtime signals include successful AdminQ init, firmware version query, no critical queue bits, and valid command return statuses in `sq_last_status`.
- Dynamic debug masks `ICE_DBG_AQ_MSG`, `ICE_DBG_AQ_DESC`, and `ICE_DBG_AQ_DESC_BUF` provide descriptor and buffer traces.
- Reset/unload tests should exercise `ice_shutdown_all_ctrlq()` followed by `ice_init_all_ctrlq()` without destroying locks.
