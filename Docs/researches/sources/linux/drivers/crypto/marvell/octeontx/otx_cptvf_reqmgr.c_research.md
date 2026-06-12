# Research: sources/linux/drivers/crypto/marvell/octeontx/otx_cptvf_reqmgr.c

## Purpose
Implements the VF-side request manager for OcteonTX CPT. It maps scatter-gather buffers for DMA, builds CPT instruction and result buffers, tracks in-flight requests in a pending queue, rings the hardware doorbell, decodes completion codes, and invokes upper-layer callbacks.

## Important APIs/Data Structures
- `otx_cpt_do_request()` is the public submission entry point.
- `setup_sgio_list()` and `setup_sgio_components()` build DMA-visible gather/scatter lists and the completion/result area.
- `process_request()` allocates a pending entry, fills `union otx_cpt_inst_s`, and submits it through the VF command queue.
- `process_pending_queue()` and `otx_cpt_post_process()` retire completed requests.
- Key structures are `struct otx_cpt_pending_queue`, `struct otx_cpt_pending_entry`, `struct otx_cpt_info_buffer`, and `struct otx_cpt_req_info`.

## Control Flow
- The algorithm layer calls `otx_cpt_do_request()`, which verifies device readiness and SE/AE request compatibility before delegating to `process_request()`.
- `process_request()` allocates and DMA-maps SG metadata, claims a pending-queue slot under lock, prepares the command words and CPT instruction, copies it into the circular command queue, and rings the doorbell.
- The VF DONE interrupt schedules a tasklet, which calls `otx_cpt_post_process()`, which in turn drains `process_pending_queue()`.
- Completion processing decodes hardware and microcode status, optionally warns on timeouts, resumes blocked senders when queue pressure drops, frees the pending entry, and finally invokes the original callback with the result and info buffer.

## Dependencies
- Uses queue and device state from `otx_cptvf.h`.
- Uses hardware structures and completion codes from `otx_cpt_hw_types.h` through `otx_cptvf_reqmgr.h`.
- Expects upper-layer callbacks from `otx_cptvf_algs.c` to own final crypto completion semantics.

## Integration Points
- Sits between VF crypto algorithm builders and the hardware queue programmed by `otx_cptvf_main.c`.
- Consumes the `struct otx_cpt_req_info` layout defined in `otx_cptvf_reqmgr.h` and emits `union otx_cpt_inst_s` hardware commands defined in `otx_cpt_hw_types.h`.

## Risks
- Queue-pressure signaling via `-EBUSY` and `resume_sender` is subtle and depends on callback cooperation from upper layers.
- DMA mapping cleanup is spread across setup, error, and completion paths, making resource ownership brittle.
- Completion timeout handling does not fail the request immediately; it periodically grants extra time, which can hide hardware stalls during diagnosis.
- A small bug in SG buffer counting or DMA length calculation would surface as cryptic hardware or microcode failures.

## Test/Build Signals
- Runtime signals include successful asynchronous completion, absence of queue starvation, correct callback ordering, and no leaked DMA mappings.
- Good tests cover large SG lists, backpressure behavior near queue saturation, timeout paths, and invalid SE/AE routing requests.
