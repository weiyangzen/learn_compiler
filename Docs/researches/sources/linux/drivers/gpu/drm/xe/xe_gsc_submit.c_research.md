# Research: sources/linux/drivers/gpu/drm/xe/xe_gsc_submit.c

## Purpose
`xe_gsc_submit.c` provides common helpers for formatting GSC HECI command headers, validating GSC replies, handling pending replies, and submitting kernel packets to GSC through a GSCCS batch.

## Important APIs and Data Structures
The exported helpers are `xe_gsc_create_host_session_id`, `xe_gsc_emit_header`, `xe_gsc_poison_header`, `xe_gsc_check_and_update_pending`, `xe_gsc_read_out_header`, and `xe_gsc_pkt_submit_kernel`. The key protocol structure is `struct intel_gsc_mtl_header`; packet submission uses `GSC_HECI_CMD_PKT`, `struct xe_bb`, `struct xe_sched_job`, and a completion fence.

## Control Flow
Header emission clears the header region, writes the validity marker, HECI client id, optional host session handle with client id encoded in the top byte, header version, and total message size. Reply reading checks the marker, status, and minimum payload size before returning the payload offset. Kernel packet submission builds an eight-dword batch with input and output GGTT addresses and sizes, submits it on `gsc->q`, waits up to one second for the fence, and frees the BB.

## Dependencies
This file depends on GSC command ABI headers, BB/job submission, exec queues, Xe assertions, iosys map helpers, and GT container layout for `gsc_to_gt`.

## Integration Points
`xe_gsc.c` uses these helpers for compatibility version queries. `xe_gsc_proxy.c` uses them for proxy request/reply exchange. Future GSC clients can use the same header and packet helpers for kernel-originated HECI traffic.

## Risks
The top eight bits of nonzero host session handles are reserved for the client id, so callers must pass untagged handles. Packet submission requires valid GGTT input/output buffers and an initialized permanent GSC queue. Reply validation catches basic header corruption but only checks minimum payload size, so higher-level protocol payload validation remains the caller's responsibility. One-second fence timeouts can fail slow or wedged GSCCS submissions.

## Test and Build Signals
Build validates protocol ABI availability and GSC command definitions. Runtime tests should cover valid replies, poisoned stale replies returning `-EPROTO`, short payload returning `-ENODATA`, nonzero status returning `-EINVAL`, and packet timeout handling.
