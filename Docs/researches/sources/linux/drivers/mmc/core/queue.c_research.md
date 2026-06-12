# Research: sources/linux/drivers/mmc/core/queue.c

## Purpose
`queue.c` bridges MMC block requests to the Linux blk-mq layer. It allocates the request queue and tag set, maps scatterlists, classifies request issue type, manages CQE/HSQ limits, handles request timeouts and recovery, and exposes queue suspend/resume/cleanup helpers to the MMC block layer.

## Important APIs and Data Structures
- Public functions are `mmc_init_queue()`, `mmc_cleanup_queue()`, `mmc_queue_suspend()`, `mmc_queue_resume()`, `mmc_queue_map_sg()`, `mmc_issue_type()`, `mmc_cqe_check_busy()`, and `mmc_cqe_recovery_notifier()`.
- `static const struct blk_mq_ops mmc_mq_ops` supplies `.queue_rq`, `.init_request`, `.exit_request`, `.complete`, and `.timeout`.
- `struct mmc_queue` and `struct mmc_queue_req` are declared in `queue.h`.
- CQE state uses `mq->in_flight[]`, `mq->cqe_busy`, `mq->recovery_needed`, `mq->in_recovery`, and work items for recovery/completion.

## Control Flow
- `mmc_init_queue()` initializes `mq`, computes whether DMA segment merge is available, sets up the blk-mq tag set, chooses CQE hardware queue depth or default queue depth, allocates the disk/queue, initializes work items and wait queues, and configures crypto.
- `mmc_alloc_disk()` derives queue limits from host/card constraints: discard/secure erase/write zeroes, max sectors, logical block size, DMA segment constraints, SPI stable writes, timeout, and DMA max segment size.
- `mmc_mq_queue_rq()` rejects removed cards, determines issue type, checks recovery/busy/DCMD/HSQ constraints under the lock, marks the queue busy, increments in-flight counts, claims the card for the first request, starts the blk-mq request, and calls `mmc_blk_mq_issue_rq()`.
- If issue start fails or returns busy, it rolls back in-flight accounting and releases the card when no requests remain.
- Timeout handling routes CQE async/DCMD requests to host `cqe_timeout()` and may schedule recovery; sync requests reset the timer because core MMC owns those timeouts.
- Recovery work claims the card, calls CQE or non-CQE block recovery, clears recovery state, finishes HSQ recovery if needed, releases the card, and restarts hardware queues.
- Suspend quiesces the queue and claims/releases the host to drain outstanding work; resume unquiesces it.
- Cleanup unquiesces if needed, cancels recovery, frees the tag set, flushes completion work, and clears `mq->card`.

## Dependencies
- Depends on blk-mq, block request operations, scatterlist, DMA mapping, freezer/backing device headers, and MMC block/core/host/card/crypto helpers.
- Calls into `block.c` APIs such as `mmc_blk_mq_issue_rq()`, `mmc_blk_mq_complete()`, `mmc_blk_mq_recovery()`, `mmc_blk_cqe_recovery()`, and completion work.
- Uses host CQE callbacks via `host->cqe_ops`.

## Integration Points
- `block.c` owns the higher-level MMC block device and uses these queue helpers for gendisk setup and teardown.
- CQE-capable hosts depend on issue classification and queue depth matching hardware tags.
- Crypto queue setup integrates inline encryption capabilities into the request queue.
- Card PM/removal paths rely on suspend/cleanup behavior to drain or cancel request activity.

## Risks
- In-flight accounting and card get/put balance must remain exact across success, busy, and failed-to-start paths.
- CQE DCMD limitation permits only one direct command; missing this can violate hardware constraints.
- `mq->busy` serializes dispatch because parallel dispatch is not supported; relaxing it would require wider auditing.
- Timeout behavior deliberately differs for CQE and sync paths; wrong classification can leave requests uncompleted or repeatedly reset.
- Queue limits must reflect card erase geometry and host DMA constraints or the block layer may submit unsupported requests.

## Test and Build Signals
- Build requires blk-mq and MMC block support.
- Runtime validation includes successful disk allocation, normal read/write/flush/discard operation, CQE queueing, timeout recovery, suspend/resume drain, and cleanup on removal.
- Diagnostic signals include blk-mq timeout callbacks, CQE recovery work, and request start return codes from `mmc_blk_mq_issue_rq()`.
