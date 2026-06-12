# Research: sources/linux/drivers/scsi/lpfc/lpfc_bsg.c

## Purpose

`lpfc_bsg.c` implements the LPFC Fibre Channel BSG management interface. It is the bridge between `bsg_job` requests from the FC transport and LPFC driver operations such as remote-port ELS, remote-port CT management commands, vendor-specific host commands, diagnostic loopback/link testing, mailbox passthrough, firmware RAS log access, trunk status, and congestion-buffer reporting.

The file also owns the BSG timeout path and the unsolicited CT event path used by management applications. Most operations are asynchronous: the request routine installs driver-private `job->dd_data`, issues an IOCB or mailbox command, and a completion callback copies response data and calls `bsg_job_done()`.

## Important APIs and Data Structures

- Public entry points exported through `lpfc_crtn.h`:
  - `lpfc_bsg_request(struct bsg_job *)`
  - `lpfc_bsg_timeout(struct bsg_job *)`
  - `lpfc_bsg_ct_unsol_event(struct lpfc_hba *, struct lpfc_sli_ring *, struct lpfc_iocbq *)`
  - `lpfc_bsg_ct_unsol_abort(struct lpfc_hba *, struct hbq_dmabuf *)`
  - `lpfc_check_fwlog_support(struct lpfc_hba *)`
- `struct bsg_job_data` is the per-job private object. Its `type` selects one of `TYPE_EVT`, `TYPE_IOCB`, or `TYPE_MBOX`; `set_job` is cleared under `ct_ev_lock` to prevent double completion during timeout or completion races.
- `struct lpfc_bsg_event` tracks CT-event registrations by `type_mask`, `req_id`, and `reg_id`; queues pending `event_data` on `events_to_get` and `events_to_see`; uses `kref` for lifetime and `wq` for loopback waits.
- `struct lpfc_bsg_iocb` stores issued IOCB state: command IOCBQ, optional response DMA buffer, and node reference.
- `struct lpfc_bsg_mbox` stores mailbox command state: `LPFC_MBOXQ_t`, mailbox image, DMA pages, and extended mailbox length/offset metadata.
- DMA helpers include `lpfc_alloc_bsg_buffers()`, `lpfc_free_bsg_buffers()`, and `lpfc_bsg_copy_data()`, which translate between BSG scatterlists and LPFC DMA buffer lists.
- Diagnostic helpers use `struct lpfc_dmabufext` to remember DMA buffer size and BDE count for loopback data buffers.

## Control Flow

`lpfc_bsg_request()` dispatches by FC BSG message code:

- `FC_BSG_HST_VENDOR` goes to `lpfc_bsg_hst_vendor()`.
- `FC_BSG_RPT_ELS` goes to `lpfc_bsg_rport_els()`.
- `FC_BSG_RPT_CT` goes to `lpfc_bsg_send_mgmt_cmd()`.
- Unknown message codes return `-EINVAL` and set `reply_payload_rcv_len` to zero.

Remote-port ELS requests use `lpfc_prep_els_iocb()`, copy the request payload into driver-owned DMA memory, install `lpfc_bsg_rport_els_cmp()`, and issue on the ELS ring. The completion handler maps IOCB status into BSG result codes, handles `IOSTAT_LS_RJT` by filling `ctels_reply`, copies response payload on success, frees the ELS IOCB, drops the node reference, and completes the job if it was not timed out.

Remote-port CT management commands allocate a BPL page plus request and reply DMA buffers, copy request scatterlist data into outbound buffers, prepare a generic request IOCB, and issue it on the ELS ring. `lpfc_bsg_send_mgmt_cmd_cmp()` copies placed response data back to the reply scatterlist, maps local rejects such as sequence timeout and invalid RPI, frees all DMA buffers, releases the IOCB and node, and completes the job.

Vendor command dispatch in `lpfc_bsg_hst_vendor()` handles CT event registration/get, management responses, diagnostic mode and tests, mailbox passthrough, forced link speed support, RAS firmware-log commands, trunk info, and congestion-buffer info. Unsupported vendor commands return `-EINVAL`.

Unsolicited CT events flow through `lpfc_bsg_ct_unsol_event()`. It matches registered waiters by `FC_REG_CT_EVENT` and `FsType`, copies received DMA data into an `event_data`, stores SLI4 CT context (`rxid`, `oxid`, `SID`) when needed for later response, queues the event, wakes loopback waiters, or completes a pending SET_EVENT job. `lpfc_bsg_ct_unsol_abort()` invalidates matching SLI4 CT context when an abort frame is received.

Management CT responses use `lpfc_bsg_send_mgmt_rsp()`, which builds outbound DMA buffers from the request payload, then `lpfc_issue_ct_rsp()` sends `CMD_XMIT_SEQUENCE64_*` on the exchange identified by the provided tag. SLI4 consumes and invalidates `phba->ct_ctx[tag]`.

Diagnostic flow has two families:

- SLI3 loopback mode blocks SCSI requests, drains FCP completions, brings link down, initializes link with loopback flags, waits for ready, and unblocks requests.
- SLI4 loopback mode uses SLI4 link diagnostic mailbox commands, selective reset, loopback setup for internal/external or trunked links, VFI registration setup, and link-state waits.

`lpfc_bsg_diag_loopback_run()` sends a CT payload to the same port in loopback mode. It validates equal request/reply lengths, registers a self RPI, obtains XRIs for SLI3, posts receive buffers, creates a temporary CT event waiter, builds an ELX loopback CT request, issues a transmit sequence, waits for the unsolicited event, copies returned data without the loopback header, and tears down RPI, event, IOCBs, and DMA buffers.

Mailbox passthrough starts at `lpfc_bsg_mbox_cmd()` and `lpfc_bsg_issue_mbox()`. It copies the user mailbox image from the BSG payload, validates size and command access, handles special DMA/BDE rewrites for BIU diagnostics, event log reads, SLI4 dump/update/config mailboxes, and either polls offline or issues asynchronously with `lpfc_bsg_issue_mbox_cmpl()`. Completion copies the mailbox response and extended data back to the BSG reply payload.

SLI_CONFIG external-buffer mailbox handling is a stateful sub-protocol using `phba->mbox_ext_buf_ctx`. `lpfc_bsg_handle_sli_cfg_ext()` distinguishes the first mailbox buffer from follow-up external buffers by `extMboxTag` and `extSeqNum`, validates sequencing, handles read and write paths, allocates DMA pages, patches MSE/HBD descriptors, and completes sessions through read/write mailbox callbacks. Invalid tags, sequence gaps, or state mismatches reset or abort the session with `-EPIPE`.

RAS and reporting commands are synchronous BSG vendor handlers. They check request/reply sizes, consult adapter state, fill vendor reply structures or copy data to reply scatterlists, and complete the job on success.

`lpfc_bsg_timeout()` uses `job->dd_data` to determine whether the timed-out request is an IOCB, event, or mailbox. IOCBs are either removed from the pending ring queue and cancelled or aborted by IOTAG if already outstanding. Mailbox external-buffer commands mark the context as aborted. The function returns zero to satisfy FC transport timeout expectations.

## Dependencies

This file depends on Linux kernel BSG, SCSI, PCI, scatterlist, waitqueue, spinlock, mempool, DMA, and vmalloc APIs. Driver dependencies come from LPFC headers for HBA/vport/node state, IOCB/WQE and mailbox definitions, SLI2/3/4 helpers, RAS state, debug logging, and bitfield macros.

The implementation calls into SLI helpers such as `lpfc_sli_issue_iocb()`, `lpfc_sli_issue_iocb_wait()`, `lpfc_sli_issue_mbox()`, `lpfc_sli_issue_mbox_wait()`, `lpfc_sli_prep_gen_req()`, `lpfc_sli_prep_xmit_seq64()`, `lpfc_sli_release_iocbq()`, `lpfc_sli_cancel_iocbs()`, `lpfc_sli_issue_abort_iotag()`, and DMA helpers such as `lpfc_mbuf_alloc()`, `lpfc_mbuf_free()`, `lpfc_bsg_dma_page_alloc()`, and `lpfc_bsg_dma_page_free()`.

It also depends on adapter state fields including `phba->ct_ev_waiters`, `phba->ct_ev_lock`, `phba->ct_ctx`, `phba->mbox_ext_buf_ctx`, `phba->ras_fwlog`, `phba->sli4_hba`, `phba->link_state`, `phba->link_flag`, and `vport->fc_flag`.

## Integration Points

- The FC transport calls `lpfc_bsg_request()` for SGIOv4/BSG commands and `lpfc_bsg_timeout()` when a job expires.
- The unsolicited CT receive path calls `lpfc_bsg_ct_unsol_event()` to feed management applications and loopback tests.
- The SLI4 unsolicited abort path calls `lpfc_bsg_ct_unsol_abort()` to invalidate CT response context.
- Mailbox and IOCB completions enter this file through function pointers installed in `LPFC_MBOXQ_t` and `lpfc_iocbq`.
- `lpfc_bsg.h` defines the vendor command numbers and user-visible payload structures that this file parses.
- `lpfc_crtn.h` exposes this file's public functions and declares the driver helpers consumed by it.

## Risks

- Race handling is delicate. Completion and timeout both manipulate `job->dd_data` and `dd_data->set_job` under `ct_ev_lock`; missed locking or stale `dd_data` would risk double completion or use-after-free.
- DMA-buffer lifetime is complex, especially in error paths and multi-buffer SLI_CONFIG sessions. The code often transfers ownership to completion handlers, so incorrect early cleanup can leak pages or free memory still owned by firmware.
- SLI_CONFIG external-buffer handling is stateful across multiple BSG calls. Bad `extMboxTag`/`extSeqNum` ordering resets the session; missing reset on an unusual error could leave the adapter context stuck.
- Several paths depend on payload length validation before scatterlist copies. Incorrect request/reply lengths can lead to truncation, `-ERANGE`, `-E2BIG`, or broken user ABI expectations.
- Diagnostic loopback changes link state, blocks/unblocks SCSI requests, manipulates `LS_LOOPBACK_MODE`, and may reset the port. Failures between mode entry and exit are high impact.
- SLI revision branches are numerous. SLI3, SLI4, HBQ, trunked-link, and interface type checks must stay aligned with hardware capabilities.
- RAS firmware-log reading assumes stopped logging and copies from DMA-backed log buffers by computed offset. Inadequate bounds from user `read_size`/`read_offset` would be a key audit area.

## Test and Build Signals

- Compile coverage should include this file with `lpfc_bsg.h` and `lpfc_crtn.h`; missing prototypes or struct field drift will surface as kernel build failures.
- Functional signals include successful FC BSG ELS and CT passthrough, vendor mailbox passthrough, CT event registration/get, CT management response, and timeout-triggered IOCB abort without double completion.
- Hardware or driver-integration testing is needed for SLI3 and SLI4 diagnostic loopback, link diagnostic tests, SLI_CONFIG multi-buffer read/write commands, RAS firmware-log start/stop/read, trunk status, and congestion-buffer reads.
- Negative tests should cover undersized request/reply headers, oversized payloads, illegal mailbox commands while online, unsupported SLI_CONFIG opcodes, broken external-buffer sequencing, no CT event available, link-down loopback attempts, and timeout races.
