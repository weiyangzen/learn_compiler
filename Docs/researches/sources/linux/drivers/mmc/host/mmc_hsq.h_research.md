# Research: sources/linux/drivers/mmc/host/mmc_hsq.h

## Purpose
This header declares the data structures and public helpers for MMC Host Software Queue support. It defines queue sizing constants, per-slot request storage, the `struct mmc_hsq` state object, and the init/PM/finalize APIs used by host drivers.

## Important APIs/Data Structures
- `HSQ_NUM_SLOTS` is 64, and `HSQ_INVALID_TAG` uses that out-of-range value as a sentinel.
- `HSQ_NORMAL_DEPTH` is 2; `HSQ_PERFORMANCE_DEPTH` is 5 for specific 4 KiB random write patterns.
- `struct hsq_slot` stores a queued `struct mmc_request *`.
- `struct mmc_hsq` stores the associated host, active request, wait queue, slot array, lock, retry work, tag chain, queue counters, and enabled/waiting/recovery flags.
- Public functions are `mmc_hsq_init()`, `mmc_hsq_suspend()`, `mmc_hsq_resume()`, and `mmc_hsq_finalize_request()`.

## Control Flow
The header itself has no executable flow, but it defines the state used by `mmc_hsq.c`: requests are queued in numbered slots, linked by `tag_slot`, dispatched from `next_tag`, appended at `tail_tag`, and guarded by `lock`. Idle waits use `wait_queue`, and unusual atomic dispatch failures are retried through `retry_work`.

## Dependencies
- The including file must provide MMC request/host declarations and kernel synchronization/workqueue types.
- The implementation depends on MMC CQE integration but this header keeps only the HSQ-facing declarations.

## Integration Points
- Included by `mmc_hsq.c` and by host drivers that embed a `struct mmc_hsq` and initialize HSQ support.
- Host drivers call `mmc_hsq_finalize_request()` from their completion path to hand completed requests back to the software queue.
- Suspend/resume wrappers allow PM code to disable and re-enable the queue.

## Risks
- Queue sizes and depth policy are compile-time constants; changing them requires checking CQE tag assumptions and `tag_slot` bounds.
- `HSQ_INVALID_TAG` must remain outside valid slot indices.
- The header exposes the full state struct, so host drivers could accidentally mutate fields that should be owned by the HSQ implementation.

## Test/Build Signals
- Build coverage comes from compiling `mmc_hsq.c` and any host that includes this header.
- Runtime behavior is validated indirectly through successful CQE request dispatch, idle waits, recovery transitions, and finalization calls.
