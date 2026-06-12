# Research: sources/linux/drivers/scsi/lpfc/lpfc_nvme.h

## Purpose

`lpfc_nvme.h` is the shared NVMe-over-Fibre-Channel contract for the lpfc driver. It defines constants, private transport structures, target exchange state/flag values, and cross-file helper prototypes used by the NVMe initiator implementation in `lpfc_nvme.c` and the NVMe target implementation in `lpfc_nvmet.c`.

The header is intentionally compact but high impact: it is where initiator and target code agree on how local ports, remote ports, FCP request private data, target-port stats, and asynchronous exchange contexts are represented.

## Important APIs/Data Structures

- `LPFC_NVME_DEFAULT_SEGS`, `LPFC_NVMET_DEFAULT_SEGS`: default SGL segment limits advertised to the NVMe FC initiator and target transports.
- `LPFC_NVME_ERSP_LEN`, `LPFC_NVMET_SUCCESS_LEN`: protocol response sizes used by completion formatting and response suppression logic.
- `LPFC_NVME_WAIT_TMO`, `LPFC_NVMET_WAIT_TMO`, `LPFC_NVME_LS_TIMEOUT`: wait and LS timeout constants for unregister and LS paths.
- `LPFC_NVME_EXPEDITE_XRICNT`, `LPFC_NVME_FB_SHIFT`, `LPFC_NVME_MAX_FB`: resource/first-burst related initiator constants.
- `lpfc_ndlp_get_nrport(ndlp)`: protects callers from using an NVMe remote-port binding while `NVME_XPT_UNREG_WAIT` is set.
- `struct lpfc_nvme_qhandle`: transport queue handle with hardware queue index, transport queue index, and CPU id captured at queue creation.
- `struct lpfc_nvme_lport`: initiator local-port private data, including the owning `lpfc_vport`, unregister completion, and LS/FCP atomic counters.
- `struct lpfc_nvme_rport`: initiator remote-port private data binding NVMe transport `remoteport` to an lpfc `ndlp` and local-port private data.
- `struct lpfc_nvme_fcpreq_priv`: per-NVMe-FCP-request private pointer back to the active `struct lpfc_io_buf`.
- `struct lpfc_nvmet_tgtport`: target-port private data with the owning `phba`, unregister completion, host-invalidation state, and detailed LS/FCP/abort/defer counters.
- `struct lpfc_nvmet_ctx_info`: per-CPU/per-MRQ target context free-list metadata, including list lock, next/start CPU pointers, and context count.
- `lpfc_get_ctx_list(phba, cpu, mrq)`: computes the target context-list slot for a CPU and MRQ.
- `LPFC_NVME_STE_*`: target asynchronous exchange lifecycle states, from LS/FCP receive through data, abort, done, and free.
- `LPFC_NVME_*` flags: per-exchange flags for in-progress IO, abort operations, exchange-busy completion, deferred release, received ABTS, context reuse, WQ-full deferral, and transport abort notification.
- `struct lpfc_async_xchg_ctx`: central target-side exchange context containing transport request storage, list linkage, node/LS/WQE/abort pointers, addressing, state, flags, receive buffer, context buffer, hardware queue, and optional debug timestamps.
- Exported cross-file prototypes:
  - `__lpfc_nvme_ls_req`
  - `__lpfc_nvme_ls_req_cmp`
  - `__lpfc_nvme_ls_abort`
  - `lpfc_nvme_unsol_ls_issue_abort`
  - `__lpfc_nvme_xmt_ls_rsp`
  - `__lpfc_nvme_xmt_ls_rsp_cmp`

## Control Flow

The header has no executable control flow, but it defines the state machines used by the two C files:

1. Initiator local/remote ports are represented by `lpfc_nvme_lport` and `lpfc_nvme_rport`, then referenced through NVMe FC transport private pointers.
2. Initiator FCP submissions use `lpfc_nvme_fcpreq_priv.nvme_buf` to map a transport request to an lpfc IO buffer for completion and abort.
3. Target receive paths allocate an `lpfc_async_xchg_ctx`, move it through `LPFC_NVME_STE_RCV`, `LPFC_NVME_STE_DATA`, `LPFC_NVME_STE_DONE`, or abort states, and finally recycle it with `LPFC_NVME_STE_FREE`.
4. Target abort and exchange-busy paths use flags such as `LPFC_NVME_ABORT_OP`, `LPFC_NVME_XBUSY`, and `LPFC_NVME_CTX_RLS` to decide whether release is immediate or deferred through an abort list.
5. Shared LS helpers allow target code to reuse initiator LS request and LS response completion code without duplicating the WQE completion contract.

## Dependencies

This header depends directly on Linux NVMe FC interfaces:

- `<linux/nvme.h>`
- `<linux/nvme-fc-driver.h>`
- `<linux/nvme-fc.h>`

It also assumes lpfc core types are already visible in translation units that include it, including `struct lpfc_vport`, `struct lpfc_hba`, `struct lpfc_nodelist`, `struct lpfc_io_buf`, `struct lpfc_iocbq`, `struct lpfc_sli4_hdw_queue`, `struct rqb_dmabuf`, `struct lpfc_nvmet_ctxbuf`, `struct lpfc_wcqe_complete`, and lpfc flag definitions.

## Integration Points

- `lpfc_nvme.c` consumes the initiator structs, constants, queue handle, and shared LS prototypes.
- `lpfc_nvmet.c` consumes the target port, context-list, exchange-state, exchange-flag, and shared LS prototypes.
- NVMe FC initiator transport private allocation sizes are matched to `lpfc_nvme_lport`, `lpfc_nvme_rport`, and `lpfc_nvme_fcpreq_priv`.
- NVMe FC target transport private allocation size is matched to `lpfc_nvmet_tgtport`.
- Debugfs builds expand `lpfc_async_xchg_ctx` with timestamp fields used by target latency accounting in `lpfc_nvmet.c`.

## Risks

- `lpfc_async_xchg_ctx` is shared across receive, completion, abort, WQ-full, and release paths; state/flag misuse can cause double release, leaked receive buffers, missed transport abort notification, or use-after-free.
- `lpfc_ndlp_get_nrport` intentionally hides rports during unregister wait; callers that bypass it may race transport unregister.
- Context-list indexing depends on `cfg_nvmet_mrq` and `num_possible_cpu`; mismatches in allocation or CPU/MRQ indexing would corrupt per-CPU context pools.
- Several counters are diagnostic only. Counter increments are not a correctness substitute for state transitions under the appropriate locks.
- Debug timestamp fields are conditional; code outside `CONFIG_SCSI_LPFC_DEBUG_FS` must not depend on them.

## Test/Build Signals

- Build coverage requires both `CONFIG_NVME_FC` and `CONFIG_NVME_TARGET_FC` combinations because this header declares shared pieces for both directions.
- `CONFIG_SCSI_LPFC_DEBUG_FS` changes the size/layout of `lpfc_async_xchg_ctx`, so debugfs and non-debugfs builds should both compile.
- Useful runtime signals are the atomic counters embedded in `lpfc_nvme_lport` and `lpfc_nvmet_tgtport`, plus logs from state mismatch sites in the C files.
- Header regressions usually surface as compile failures in `lpfc_nvme.c`/`lpfc_nvmet.c` or as transport-private size mismatches during NVMe FC registration.
