# Research: sources/linux/drivers/scsi/lpfc/lpfc_nvmet.c

## Purpose

`lpfc_nvmet.c` implements the NVMe-over-FC target side of the lpfc driver. It registers an `nvmet_fc_target_template`, allocates and recycles target exchange contexts, accepts unsolicited NVMe LS and FCP frames, forwards them to the NVMe target FC transport, formats target response/data WQEs, handles aborts and exchange-busy cleanup, and tears down target-port resources.

The file also implements shared LS response helpers used by both target and initiator code.

## Important APIs/Data Structures

- WQE templates:
  - `lpfc_tsend_cmd_template`
  - `lpfc_treceive_cmd_template`
  - `lpfc_trsp_cmd_template`
  - initialized by `lpfc_nvmet_cmd_template`
- Context lookup/release:
  - `lpfc_nvmet_get_ctx_for_xri`
  - `lpfc_nvmet_get_ctx_for_oxid`
  - `lpfc_nvmet_defer_release`
  - `lpfc_nvmet_ctxbuf_post`
- Shared LS response path:
  - `__lpfc_nvme_xmt_ls_rsp`
  - `__lpfc_nvme_xmt_ls_rsp_cmp`
  - `lpfc_nvmet_xmt_ls_rsp`
  - `lpfc_nvmet_xmt_ls_rsp_cmp`
  - `lpfc_nvmet_prep_ls_wqe`
- FCP target path:
  - `lpfc_nvmet_unsol_fcp_event`
  - `lpfc_nvmet_unsol_fcp_buffer`
  - `lpfc_nvmet_process_rcv_fcp_req`
  - `lpfc_nvmet_fcp_rqst_defer_work`
  - `lpfc_nvmet_xmt_fcp_op`
  - `lpfc_nvmet_prep_fcp_wqe`
  - `lpfc_nvmet_xmt_fcp_op_cmp`
  - `lpfc_nvmet_xmt_fcp_release`
  - `lpfc_nvmet_defer_rcv`
- Target transport lifecycle:
  - `lpfc_nvmet_create_targetport`
  - `lpfc_nvmet_update_targetport`
  - `lpfc_nvmet_destroy_targetport`
  - `lpfc_nvmet_targetport_delete`
  - `lpfc_nvmet_setup_io_context`
  - `lpfc_nvmet_cleanup_io_context`
- Target transport callbacks in `lpfc_tgttemplate`:
  - targetport delete
  - LS response transmit
  - FCP operation transmit
  - FCP abort
  - FCP request release
  - deferred receive release
  - discovery event
  - LS request/abort
  - host release/address helpers
- Abort and error paths:
  - `lpfc_nvmet_xmt_fcp_abort`
  - `lpfc_nvmet_sol_fcp_issue_abort`
  - `lpfc_nvmet_unsol_fcp_issue_abort`
  - `lpfc_nvmet_unsol_issue_abort`
  - `lpfc_nvme_unsol_ls_issue_abort`
  - `lpfc_nvmet_sol_fcp_abort_cmp`
  - `lpfc_nvmet_unsol_fcp_abort_cmp`
  - `lpfc_nvmet_xmt_ls_abort_cmp`
  - `lpfc_sli4_nvmet_xri_aborted`
  - `lpfc_nvmet_rcv_unsol_abort`
  - `lpfc_nvmet_wqfull_flush`
  - `lpfc_nvmet_wqfull_process`
- Host management:
  - `lpfc_nvmet_host_traddr`
  - `lpfc_nvmet_host_release`
  - `lpfc_nvmet_invalidate_host`
  - `lpfc_nvmet_discovery_event`

## Control Flow

Target setup begins in `lpfc_nvmet_create_targetport`. It first allocates per-XRI context resources through `lpfc_nvmet_setup_io_context`, then registers a target port with `nvmet_fc_register_targetport` when `CONFIG_NVME_TARGET_FC` is enabled. The target template advertises hardware queues, SGL segment limits, the read-data-response feature, callback operations, and target private size. On success, `struct lpfc_nvmet_tgtport` is initialized with the HBA pointer and all counters are reset.

Context setup creates a per-CPU/per-MRQ array of `lpfc_nvmet_ctx_info` free lists, then allocates one `lpfc_nvmet_ctxbuf` per target XRI. Each context buffer owns an `lpfc_async_xchg_ctx`, an IOCBQ/WQE, an NVMET SGL/XRI, and deferred work. Contexts are distributed across MRQ/CPU lists. If a receive CPU's list is empty, `lpfc_nvmet_replenish_context` steals a list from another CPU in the same MRQ silo.

Unsolicited target FCP receive starts in `lpfc_nvmet_unsol_fcp_event`, which rejects NULL buffers and disabled target support, then calls `lpfc_nvmet_unsol_fcp_buffer`. The buffer path obtains a context, parses FC header OXID/SID/size, attaches the receive buffer and context to the active list, initializes state as `LPFC_NVME_STE_RCV`, increments receive counters, and either processes immediately or queues `defer_work` based on CQ workload.

`lpfc_nvmet_process_rcv_fcp_req` forwards the command payload to `nvmet_fc_rcv_fcp_req`. A return of `0` means the target transport accepted the command; the receive buffer is reposted unless the context was reused concurrently. A return of `-EOVERFLOW` means the transport deferred receive ownership, so a replacement RQ buffer is posted and the original buffer is released later through `lpfc_nvmet_defer_rcv`. Other errors move the context to deferred release and issue an unsolicited abort.

Target FCP transmit uses `lpfc_nvmet_xmt_fcp_op`. It validates unload and abort state, prepares a WQE with `lpfc_nvmet_prep_fcp_wqe`, marks IO in progress, and issues to the selected hardware queue. If the WQ is full, the WQE is queued to `wqfull_list`, `HBA_NVMET_WQFULL` is set, and later `lpfc_nvmet_wqfull_process` retries. Completion in `lpfc_nvmet_xmt_fcp_op_cmp` maps WCQE status to `nvmefc_tgt_fcp_req` status/length, handles exchange-busy, advances state/entry counters, calls transport `done`, and leaves final context recycling to `lpfc_nvmet_xmt_fcp_release` for final response operations.

`lpfc_nvmet_prep_fcp_wqe` formats TSEND, TRECEIVE, or TRSP WQEs for `NVMET_FCOP_READDATA`, `NVMET_FCOP_READDATA_RSP`, `NVMET_FCOP_WRITEDATA`, or `NVMET_FCOP_RSP`. It validates link, node state, SGL count, and exchange state; reuses or allocates the exchange WQE; fills BDE/WQE fields from templates; embeds non-success response payloads when needed; updates transfer offsets; and fills data SGEs.

Unsolicited LS receive is bridged by `lpfc_nvmet_handle_lsreq`, which forwards LS payloads to `nvmet_fc_rcv_ls_req` with the lpfc `ndlp` as hosthandle. LS responses use `__lpfc_nvme_xmt_ls_rsp`, which prepares an XMIT_SEQUENCE WQE, issues it on the exchange hardware queue, frees the receive buffer on success, and aborts the exchange if response transmit fails.

Abort handling distinguishes several cases. Transport-requested aborts enter through `lpfc_nvmet_xmt_fcp_abort`, set `LPFC_NVME_ABORT_OP`, flush WQ-full entries if needed, and choose unsolicited or solicited abort based on whether data WQEs have been issued. Received ABTS enters through `lpfc_nvmet_rcv_unsol_abort` or `lpfc_sli4_nvmet_xri_aborted`, searches abort/wait/active lists, notifies the target transport when appropriate, sends BA_ACC or BA_RJT, and coordinates release with `LPFC_NVME_CTX_RLS`, `LPFC_NVME_XBUSY`, and abort completion. LS aborts use `lpfc_nvme_unsol_ls_issue_abort`.

Target teardown in `lpfc_nvmet_destroy_targetport` flushes WQ-full lists, unregisters the target port, waits up to `LPFC_NVMET_WAIT_TMO` for the delete callback, cleans all context resources, and clears `phba->targetport`.

## Dependencies

This file depends on Linux PCI, interrupt, delay, unaligned access, CRC/checksum, SCSI, FC, and lpfc internal headers. It requires target transport APIs when `CONFIG_NVME_TARGET_FC` is enabled:

- `nvmet_fc_register_targetport`
- `nvmet_fc_unregister_targetport`
- `nvmet_fc_rcv_ls_req`
- `nvmet_fc_rcv_fcp_req`
- `nvmet_fc_rcv_fcp_abort`
- `nvmet_fc_invalidate_host`

It also reuses initiator-side LS helpers from `lpfc_nvme.c`:

- `__lpfc_nvme_ls_req`
- `__lpfc_nvme_ls_req_cmp`
- `__lpfc_nvme_ls_abort`

Important lpfc internal dependencies include SLI4 WQE issue helpers, SGL/XRI allocation, active SGL clearing, RQ buffer repost/free routines, node lookup/reference state, ABTS error handling, RRQ handling, workqueue scheduling, RSCN issue, and logging/debugfs timing support.

## Integration Points

- Registers target-facing callbacks through `lpfc_tgttemplate`.
- Shares the `lpfc_async_xchg_ctx` state machine and `lpfc_nvmet_tgtport` counters from `lpfc_nvme.h`.
- Uses `phba->targetport` as the bridge between lpfc receive paths and NVMe target FC transport callbacks.
- Uses `ndlp` as the target transport hosthandle. `lpfc_nvmet_host_release` clears `NLP_XPT_HAS_HH` and drops the node reference.
- Receives unsolicited FCP data from lpfc MRQ/RQ infrastructure and reposts buffers through lpfc RQ APIs.
- Reuses SLI4 HDWQ/WQ infrastructure and handles WQ-full retry via per-WQ `wqfull_list`.
- Coordinates abort/exchange cleanup with lpfc active target context lists, ABTS context lists, RRQ list handling, and XRI-aborted WCQEs.
- Provides shared LS response helpers used by initiator unsolicited LS handling in `lpfc_nvme.c`.

## Risks

- Target context lifecycle is complex. Contexts move between per-CPU free lists, active list, abort list, wait list, and WQ-full list; incorrect list locking or state updates can cause leaks, double recycling, or active-context corruption.
- `LPFC_NVME_CTX_RLS`, `LPFC_NVME_ABORT_OP`, and `LPFC_NVME_XBUSY` must be coordinated carefully so release waits for both transport release and firmware abort/XRI completion.
- WQ-full deferral stores WQEs outside normal issue/completion flow. Abort and teardown must flush these entries or transport requests can hang.
- Receive-buffer ownership changes on `nvmet_fc_rcv_fcp_req` return values. Mishandling `0`, `-EOVERFLOW`, or errors can repost a buffer still owned by transport or leak a replacement RQ buffer.
- `lpfc_nvmet_setup_io_context` has multiple allocation failure exits. If setup fails mid-loop, callers rely on later cleanup to free partially allocated resources.
- ABTS receive paths search multiple lists by OXID/SID/XRI and may race with normal completion/release. Missing notification to `nvmet_fc_rcv_fcp_abort` can leave the transport unaware of an abort.
- `lpfc_nvmet_prep_fcp_wqe` depends on response op, SGL count, offset tracking, SGL template state, and success-response length. Protocol layout mistakes can corrupt target data or status.
- Host invalidation is guarded by `NLP_XPT_HAS_HH`; calling target invalidation without a valid hosthandle would imbalance node references.

## Test/Build Signals

- Compile with `CONFIG_NVME_TARGET_FC=y/m` to cover target registration, receive, FCP operation, abort, and teardown paths.
- Compile with `CONFIG_NVME_TARGET_FC` disabled to verify guarded paths build and return safely.
- Compile with `CONFIG_SCSI_LPFC_DEBUG_FS` enabled to cover latency accounting in `lpfc_nvmet_ktime` and CPU/WQ validation counters.
- Runtime setup signals include successful target registration log `6026` and context allocation logs `6403`/`6408`.
- Runtime error signals worth monitoring include state mismatch logs `6410` through `6418`, WQE prep failures `6104` through `6112`, FCP drop logs `2582`/`6152`/`6153`, unregister timeout `6179`, and ABTS handling logs `6315` through `6324`.
- Functional validation should exercise unsolicited LS receive/response, target-originated LS request/abort, read-data, read-data-response, write-data, status-only response, deferred receive (`-EOVERFLOW`), context starvation/wait-list handling, WQ-full retry/flush, transport abort, received ABTS before and after transport notification, XRI-aborted WCQEs, host invalidation, targetport unregister, and debugfs timing builds.
