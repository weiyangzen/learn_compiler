# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_reqmgr.c

## Purpose
This file is the Nitrox SE request manager. It converts prepared software requests into DMA-mapped packet instructions, pushes them onto packet-input rings, maintains backlog and response lists per command queue, and processes solicited completions from hardware.

## Important APIs/Data Structures
- Queue bookkeeping states: `REQ_NOT_POSTED`, `REQ_BACKLOG`, `REQ_POSTED`.
- DMA helpers: `create_sg_component`, `dma_map_inbufs`, `dma_map_outbufs`, `softreq_map_iobuf`, `softreq_unmap_sgbufs`, `softreq_destroy`.
- Queue list helpers: `backlog_list_add`, `response_list_add`, `response_list_del`, `get_first_response_entry`, `cmdq_full`, `post_backlog_cmds`.
- Submission/completion APIs: `nitrox_process_se_request`, `backlog_qflush_work`, `pkt_slc_resp_tasklet`.
- Completion checking: `sr_completed`, `process_response_list`, `cmd_timeout`.

## Control Flow
`nitrox_process_se_request` is the external entry point. It verifies the device is ready, allocates `struct nitrox_softreq`, DMA-maps input and output scatterlists, resolves the hardware context DMA handle, picks a queue based on `smp_processor_id() % ndev->nr_queues`, fills the 64-byte packet instruction (`dptr0`, instruction header, packet header, solicited store information, and front data), and submits via `nitrox_enqueue_request`.

`nitrox_enqueue_request` first tries to flush older backlog entries, then either posts immediately with `post_se_instr`, backlogs the request if permitted, or drops it with `-ENOSPC`. `post_se_instr` copies the prepared instruction into the ring, adds the request to the response list, rings the queue doorbell, advances the circular write index, and increments posted statistics.

Completion processing is interrupt-driven through `pkt_slc_resp_tasklet`. The tasklet reads the completion counter CSR, calls `process_response_list`, acknowledges the interrupt with resend enabled, and schedules backlog flushing if needed. `process_response_list` walks posted requests in order, waits briefly for the completion word if ORH suggests possible completion, detects timeouts, removes finished requests from the response list, decrements pending counts, destroys DMA state, and invokes the request callback with the ORH low-byte status code.

## Dependencies
- Linux workqueue, tasklet, DMA API, scatterlist, and timing helpers.
- Nitrox request definitions from `nitrox_req.h`.
- Device/CSR structures from `nitrox_common.h`, `nitrox_dev.h`, and `nitrox_csr.h`.

## Integration Points
- Called by higher-level crypto code such as `nitrox_skcipher.c`.
- Depends on command-queue fields and interrupt setup performed during device initialization.
- Consumes per-request ORH/completion buffers and SG layouts established by `nitrox_req.h` helpers.
- Exposes `pkt_slc_resp_tasklet` and `backlog_qflush_work` for interrupt and deferred-work integration.

## Risks
- The completion path assumes in-order processing from the response list head; a stuck head request can stall later completions.
- `sr_completed` includes a short busy-wait window for the completion word and logs `"comp not done"` on misses, which may become noisy under latency spikes.
- DMA mapping uses `DMA_BIDIRECTIONAL` for both source and destination tables, which is conservative but broad.
- Queue selection is CPU-modulo-based rather than load-aware, so imbalance is possible.

## Test/Build Signals
- Build signals: request manager compiles against queue, CSR, and request-layout definitions from several Nitrox headers.
- Runtime signals: device statistics `posted`, `completed`, and `dropped`, plus timeout logs from `process_response_list`.
- Validation targets include backlog behavior with full queues, timeout handling, and successful callback delivery for both immediate and backlogged requests.
