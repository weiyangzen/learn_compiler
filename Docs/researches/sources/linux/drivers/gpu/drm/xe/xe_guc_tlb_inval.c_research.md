# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_tlb_inval.c

## Purpose
`xe_guc_tlb_inval.c` implements the GuC-backed backend for Xe TLB invalidation. It sends global, GGTT, ASID PPGTT, and context-selective PPGTT invalidation actions through GuC CT, handles MMIO fallback for GGTT invalidation, chains page reclamation requests, and processes invalidation completion messages.

## Important APIs/Data Structures
- Public APIs are `xe_guc_tlb_inval_init_early` and `xe_guc_tlb_inval_done_handler`.
- `send_tlb_inval` sends CT actions and increments GT TLB invalidation stats.
- Backend ops are `guc_tlb_inval_asid_ops` and `guc_tlb_inval_ctx_ops`, selected based on `xe->info.has_ctx_tlb_inval`.
- PPGTT invalidation uses GuC action arrays containing action ID, seqno, operation bits, ASID or GuC context ID, start address, and normalized length encoding.
- Page reclamation uses `XE_GUC_ACTION_PAGE_RECLAMATION` and a `drm_suballoc` GPU address when `prl_sa` is supplied.

## Control Flow
- Early init stores the GuC backpointer in `xe_tlb_inval.private` and installs ASID- or context-based ops.
- All/GGTT invalidations send compact GuC CT actions when CT and submission are enabled.
- GGTT invalidation falls back to force-wake-protected MMIO invalidation when GuC CT submission is unavailable but the device is still usable; VF paths return `-ECANCELED`.
- ASID PPGTT invalidation sends a page-selective or full invalidation depending on range support and range size.
- Context PPGTT invalidation maps ASID to VM, walks active exec queues for the GT, optionally chooses full invalidation above a queue-count threshold, and issues per-context invalidations with the real seqno only on the last request.
- Completion handler validates message length and forwards the seqno to the generic TLB invalidation completion logic.

## Dependencies
- Depends on GuC action ABI, `xe_guc_ct`, `xe_tlb_inval`, `xe_exec_queue`, `xe_vm`, `xe_sa`, MMIO/register helpers, force wake, and GT stats.
- Uses `xe_device_asid_to_vm`, VM exec queue lists, active queue refs, and `xe_exec_queue_get_unless_zero`.
- Relies on `xe_guc_ct_queue_proc_time_jiffies` for timeout estimation.

## Integration Points
- Installed as `xe_tlb_inval_ops` for the GT TLB invalidation client.
- GuC CT receive path calls `xe_guc_tlb_inval_done_handler` for G2H invalidation completion.
- VM page-table update and memory reclaim paths use the backend through generic TLB invalidation APIs.
- GGTT fallback integrates with platform-specific GuC TLB invalidation registers.

## Risks
- The file explicitly relies on GuC processing invalidations in order; seqno completion logic would need redesign if firmware ordering changes.
- Context invalidation temporarily moves VM exec queue list entries and must always restore them and drop refs.
- Range normalization must avoid overflow and must produce encodings accepted by hardware and GuC.
- Returning `-ECANCELED` is meaningful to callers and may signal waiters; changing error handling can break fence ordering.
- The full-invalidation threshold for many queues is a tuning heuristic.

## Test/Build Signals
- Build coverage should include platforms with and without context TLB invalidation and range invalidation.
- Runtime signals include CT invalidation request/complete pairs, GGTT MMIO fallback, VM ASID lookup failures, page reclamation requests, and timeout handling under CT congestion.
- Stress tests should cover invalidation while queues are deregistering, active queue list walking, and in-flight invalidations with no active context queues.
