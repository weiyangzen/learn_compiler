# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cptvf_reqmgr.c

## Purpose
This file is the VF-side request execution and completion manager. It turns a prepared `struct otx2_cpt_req_info` into a queued CPT instruction, tracks it in a pending ring, decodes completion and microcode status, applies sender backpressure/resume signaling, and invokes the upper-layer completion callbacks.

## Important APIs/data structures
- Submission path:
  - `otx2_cpt_do_request()`
  - internal `process_request()`
- Completion path:
  - `otx2_cpt_post_process()`
  - internal `process_pending_queue()`
  - `cpt_process_ccode()`
- Pending-queue helpers:
  - `get_free_pending_entry()`
  - `modulo_inc()`
  - `free_pentry()`
- Uses `struct otx2_cpt_pending_queue`, `struct otx2_cpt_pending_entry`, `struct otx2_cpt_inst_info`, and `struct otx2_cpt_req_info`.

## Control flow
- `otx2_cpt_do_request()` selects the LF by CPU index and hands the request to `process_request()`.
- `process_request()`:
  - checks LF started state,
  - asks the hardware-ops SG builder to allocate/map the request,
  - initializes the result area to `NOTDONE`,
  - acquires the pending-queue lock and waits briefly for a free ring slot,
  - marks backpressure state if the queue is nearing full,
  - records completion pointer, callback, request metadata, and timestamp,
  - builds `struct otx2_cpt_iq_command` and the final `union otx2_cpt_inst_s`,
  - emits debug dumps,
  - submits the command through `lfs->ops->send_cmd()`,
  - returns `-EINPROGRESS` normally or `-EBUSY` when the sender should pause.
- Completion interrupt tasklets call `otx2_cpt_post_process()`, which drains the pending queue from the front.
- `cpt_process_ccode()` interprets hardware and microcode status, handles timeouts by deferring retirement when completion is still `NOTDONE`, and special-cases truncated-HMAC SG write-length warnings as success.
- When a resumed sender marker is encountered `CPT_IQ_RESUME_MARGIN` entries ahead, the manager calls that request’s callback with `-EINPROGRESS` to tell the submitter it may resume queuing.

## Dependencies
- Uses `otx2_cptvf.h` and `otx2_cpt_common.h`.
- Depends on LF hardware ops for SG creation, command submission, and completion-code decoding.
- Consumes request structures prepared by `otx2_cptvf_algs.c`.

## Integration points
- `otx2_cptvf_algs.c` uses `otx2_cpt_do_request()` for all hardware-backed crypto requests.
- `otx2_cptlf.c` schedules tasklets that eventually call `otx2_cpt_post_process()`.
- `otx2_cpt_get_eng_grp_num()` exposes negotiated SE/AE group numbers back to the algorithm layer.

## Risks
- Pending-queue ordering is critical: the driver relies on ring order matching hardware execution/completion order for correct callback retirement.
- `NOTDONE` completions are retried based on timeout heuristics; a stuck completion can block the front of the queue and stall later work.
- Backpressure signaling is callback-based and only meaningful for sleepable senders; misuse by callers could lead to throughput collapse or busy loops.
- The completion path logs SG contents on faults, which is useful for diagnosis but can expose sensitive payloads in debug builds.

## Test/build signals
- Runtime signal: all async crypto completions depend on this file to retire requests and invoke callbacks.
- Queue saturation, timeout warnings, and completion-code error logs are the main observable signals for request-manager issues.
