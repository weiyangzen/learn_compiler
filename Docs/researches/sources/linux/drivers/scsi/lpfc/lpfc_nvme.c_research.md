# Research: sources/linux/drivers/scsi/lpfc/lpfc_nvme.c

## Purpose

`lpfc_nvme.c` implements the NVMe-over-FC initiator side of the lpfc driver and also provides shared LS helper routines reused by the target side. It registers an `nvme_fc_port_template`, binds NVMe FC transport local/remote ports to lpfc vports/nodes, submits NVMe FCP IO through SLI4 WQEs, handles completions and aborts, manages lpfc IO-buffer lifetime, and tears down local/remote transport state during discovery loss, unload, reset, and PCI error paths.

## Important APIs/Data Structures

- `lpfc_nvme_template`: `struct nvme_fc_port_template` advertised to the NVMe FC transport. It provides local/remote delete, queue create/delete, LS request/abort, FCP IO/abort, LS response transmit, segment limits, queue count, DMA boundary, and private-data sizes.
- Queue callbacks:
  - `lpfc_nvme_create_queue`
  - `lpfc_nvme_delete_queue`
- Transport port lifecycle:
  - `lpfc_nvme_create_localport`
  - `lpfc_nvme_destroy_localport`
  - `lpfc_nvme_update_localport`
  - `lpfc_nvme_register_port`
  - `lpfc_nvme_unregister_port`
  - `lpfc_nvme_rescan_port`
  - `lpfc_nvme_localport_delete`
  - `lpfc_nvme_remoteport_delete`
- Shared LS request helpers:
  - `__lpfc_nvme_ls_req`
  - `__lpfc_nvme_ls_req_cmp`
  - `__lpfc_nvme_ls_abort`
  - `lpfc_nvme_gen_req`
  - `lpfc_nvme_ls_req`
  - `lpfc_nvme_ls_abort`
- LS receive/response bridge:
  - `lpfc_nvme_handle_lsreq`
  - `lpfc_nvme_xmt_ls_rsp`
  - target-side response helpers declared in `lpfc_nvme.h` and implemented in `lpfc_nvmet.c`
- FCP IO path:
  - `lpfc_nvme_fcp_io_submit`
  - `lpfc_nvme_prep_io_cmd`
  - `lpfc_nvme_prep_io_dma`
  - `lpfc_nvme_adj_fcp_sgls`
  - `lpfc_nvme_io_cmd_cmpl`
- Abort and cleanup:
  - `lpfc_nvme_fcp_abort`
  - `lpfc_nvme_abort_fcreq_cmpl`
  - `lpfc_sli4_nvme_xri_aborted`
  - `lpfc_sli4_nvme_pci_offline_aborted`
  - `lpfc_nvme_wait_for_io_drain`
  - `lpfc_nvme_cancel_iocb`
  - `lpfc_nvme_flush_abts_list`
  - `lpfc_nvmels_flush_cmd`
- Internal buffer helpers:
  - `lpfc_get_nvme_buf`
  - `lpfc_release_nvme_buf`

## Control Flow

Local-port setup starts in `lpfc_nvme_create_localport`. The routine fills `nvme_fc_port_info` from the vport WWNs, updates template segment and hardware queue limits from HBA configuration, and registers with `nvme_fc_register_localport` when `CONFIG_NVME_FC` is enabled. On success, the transport-allocated private area becomes `struct lpfc_nvme_lport`, `vport->localport` is set, initiator support is enabled, and counters are initialized.

Remote-port registration starts in `lpfc_nvme_register_port`. It builds `nvme_fc_port_info` from the node DID, WWNs, role bits, and devloss timeout. It uses `lpfc_ndlp_get_nrport` to detect an existing binding, takes an `ndlp` reference only for a new registration, calls `nvme_fc_register_remoteport`, then binds the returned transport private area to `ndlp->nrport`. Unregister sets `NVME_XPT_UNREG_WAIT`, optionally lowers devloss during unload/error, calls `nvme_fc_unregister_remoteport`, severs `ndlp->nrport`, and drops the registration reference.

Queue creation maps NVMe queue ids to lpfc hardware queues. Queue 0, the admin queue, maps to hardware queue 0. IO queues use `(qidx - 1) % max_hw_queues`. The resulting `lpfc_nvme_qhandle` is passed back as the transport queue handle and later selects WQ placement unless `cfg_fcp_io_sched` chooses CPU-based steering.

LS transmit uses `lpfc_nvme_ls_req` and `__lpfc_nvme_ls_req`. The generic helper validates the `ndlp` type/state, rejects reset/unavailable WQ states, wraps transport-owned request/response DMA buffers into a temporary BPL mbuf, and calls `lpfc_nvme_gen_req` to build a `CMD_GEN_REQUEST64_WQE`. Completion runs through `lpfc_nvme_ls_req_cmp` and `__lpfc_nvme_ls_req_cmp`, updates stats, frees the BPL mbuf, calls `pnvme_lsreq->done`, drops the node reference, and releases the WQE.

Unsolicited LS receive is handled by `lpfc_nvme_handle_lsreq`. It validates the `nrport`, localport, and lport private data, then forwards payload to `nvme_fc_rcv_ls_req`. Responses are sent through `lpfc_nvme_xmt_ls_rsp`, which delegates WQE formatting and completion to the shared target-side helpers and increments initiator LS abort stats when response transmit fails.

FCP IO submit begins in `lpfc_nvme_fcp_io_submit`. It validates lport, queue handle, unload/reset flags, request private data, rport/ndlp readiness, node queue depth, CMF admission for reads, and optional expedited keep-alive handling. It obtains an lpfc IO buffer with `lpfc_get_nvme_buf`, records the transport request in both `freqpriv->nvme_buf` and `lpfc_ncmd->nvmeCmd`, optionally applies VMID tagging, prepares WQE command fields, prepares the DMA SGL, and issues the WQE to the selected hardware queue.

FCP completion in `lpfc_nvme_io_cmd_cmpl` translates SLI4 WCQE status into NVMe FC request fields. It reconstructs NVMe ERSP IUs for `CQE_CODE_NVME_ERSP`, treats valid FCP response errors as transport-visible success, marks internal errors for local rejects and offline cases, updates CMF completion latency, and calls `nCmd->done` unless exchange-busy handling requires delayed completion. `lpfc_release_nvme_buf` either returns the IO buffer to the pool or puts exchange-busy buffers onto the per-HDWQ ABTS list.

FCP abort in `lpfc_nvme_fcp_abort` uses the transport request private pointer to find the lpfc IO buffer, verifies the request still matches and is on the tx completion queue, sets/observes `LPFC_DRIVER_ABORTED`, and issues an abort WQE through `lpfc_sli4_issue_abort_iotag`. Abort completion releases only the abort WQE; final IO completion or XRI-aborted processing releases the original IO.

Teardown and error flows drain or cancel outstanding work. `lpfc_nvme_destroy_localport` unregisters localport and waits for the transport delete callback, periodically logging pending IO/ABTS/LS counts. `lpfc_nvme_wait_for_io_drain` waits for tx completion queues to empty during PCI offline handling. `lpfc_nvme_cancel_iocb`, `lpfc_nvme_flush_abts_list`, and `lpfc_nvmels_flush_cmd` synthesize local-reject completions or release abort-list buffers during reset/error cleanup.

## Dependencies

The file depends on Linux PCI, interrupt, delay, unaligned access, CRC/checksum, SCSI, FC, and NVMe FC transport headers. It also depends heavily on lpfc internal headers for SLI4 WQE/CQE formats, node discovery, vports, logging, SCSI shared IO buffers, debugfs, and core helper prototypes.

Key external transport calls include:

- `nvme_fc_register_localport`
- `nvme_fc_unregister_localport`
- `nvme_fc_register_remoteport`
- `nvme_fc_unregister_remoteport`
- `nvme_fc_set_remoteport_devloss`
- `nvme_fc_rescan_remoteport`
- `nvme_fc_rcv_ls_req`
- `nvme_fc_io_getuuid`

Key lpfc internal dependencies include WQE issue/cancel helpers, IO buffer allocation/release, node reference management, node lookup, discovery state machine events, CMF accounting, VMID lookup, ABTS error handling, heartbeat timeout issue, and logging macros.

## Integration Points

- Registers initiator-facing callbacks with the NVMe FC transport through `lpfc_nvme_template`.
- Shares LS request and LS abort helpers with `lpfc_nvmet.c`, allowing the target transport to originate LS requests with the same WQE path.
- Calls target-side `__lpfc_nvme_xmt_ls_rsp` and `__lpfc_nvme_xmt_ls_rsp_cmp` for unsolicited LS response transmit.
- Integrates remote NVMe discovery state with `struct lpfc_nodelist` through `ndlp->nrport`, `ndlp->fc4_xpt_flags`, `ndlp->nlp_type`, `ndlp->nlp_state`, and node references.
- Reuses lpfc SCSI/FCP IO buffer pools and SLI4 WQE templates while adapting command and response SGEs for NVMe FC command/response IUs.
- Integrates optional features such as CMF, VMID, first burst, debugfs timing, CPU/WQ stats, XRI rebalancing, and PCI error handling.

## Risks

- Transport and discovery races are central. Several paths guard against localport/rport/private pointers disappearing while NVMe FC transport callbacks are still in flight.
- Node reference ownership is delicate in remote-port register/unregister and LS WQE completion. Missing a put or taking an extra put can leak nodes or free active nodes.
- `lpfc_nvme_fcp_io_submit` has many early exits after CMF admission, queue-depth checks, and IO-buffer allocation; cleanup must keep counters and CMF state consistent.
- Exchange-busy completions intentionally delay completion/reuse. Incorrectly clearing `LPFC_SBUF_XBUSY` or completing too early can violate abort completion ordering.
- SGL construction depends on `cfg_xpsgl`, `border_sge_num`, `max_sgl_segments`, and transport `sg_cnt`; off-by-one errors can corrupt SGL chaining.
- Embedded command mode manually copies selected NVMe command IU words into WQE words; layout changes in the transport IU would require coordinated updates.
- Abort paths race with normal completions and protect `nvmeCmd` with `buf_lock`; bypassing that lock risks stale request pointers.
- Build-time `CONFIG_NVME_FC` gates many transport calls, so stub behavior must remain safe when NVMe FC support is disabled.

## Test/Build Signals

- Compile with `CONFIG_NVME_FC=y/m` to cover the real initiator registration, LS, FCP, abort, and teardown code.
- Compile with `CONFIG_NVME_FC` disabled to verify guarded functions return safely and references to transport APIs are excluded.
- Compile with `CONFIG_SCSI_LPFC_DEBUG_FS` enabled to cover timing fields and CPU/WQ stat checks.
- Runtime smoke signals include successful localport registration log `6005`, remoteport bind log `6022`, LS issue/completion logs, and absence of state/error logs such as `6046`, `6058`, `6062`, `6072`, `6143`, `6167`, and `6176`.
- IO-path validation should exercise admin queue keep-alive expedition, read/write/no-data requests, large SGLs, WQ issue failure, CMF reject, VMID-tagged IO, FCP response errors, ERSP completions, transport aborts, exchange-busy completions, remoteport unregister during IO, and PCI offline cleanup.
