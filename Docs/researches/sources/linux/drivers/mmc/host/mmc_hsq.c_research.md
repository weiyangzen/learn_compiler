# Research: sources/linux/drivers/mmc/host/mmc_hsq.c

## Purpose
This file implements MMC Host Software Queue support on top of the MMC command queue interface. It lets a host expose CQE-like operations while internally dispatching one request at a time to normal host `request` or `request_atomic` callbacks, with a small software queue and recovery/idle handling.

## Important APIs/Data Structures
- `mmc_hsq_init()` allocates slots, initializes queue state, attaches `mmc->cqe_ops`, and stores the queue in `mmc->cqe_private`.
- `mmc_hsq_finalize_request()` is exported for host drivers to complete the currently dispatched request and pump the next queued request.
- `mmc_hsq_suspend()` and `mmc_hsq_resume()` wrap disable/enable for PM flows.
- `mmc_hsq_ops` implements `cqe_enable`, `cqe_disable`, `cqe_request`, `cqe_post_req`, `cqe_wait_for_idle`, `cqe_recovery_start`, and `cqe_recovery_finish`.
- Queue state uses `hsq->slot[]`, `tag_slot[]`, `next_tag`, `tail_tag`, `qcnt`, `mrq`, and flags for enabled, idle wait, and recovery halt.

## Control Flow
CQE requests enter `mmc_hsq_request()`, which validates queue state, stores the request by tag, appends the tag to the software tag chain, increments the queue count, and calls `mmc_hsq_pump_requests()`. Pumping checks that no request is active, adjusts depth for repeated 4 KiB writes, removes the next queued request, and dispatches it through `request_atomic` if available or normal `request`. If `request_atomic` returns `-EBUSY`, retry work resubmits in process context. Completion is driven by host calls to `mmc_hsq_finalize_request()`, which clears the current slot, calls `mmc_cqe_request_done()`, updates next/tail tags, wakes idle waiters, and pumps the next request unless recovery is halted.

## Dependencies
- Linux MMC host/card/CQE APIs, module exports, spinlocks, wait queues, and workqueues.
- The underlying host driver must still implement ordinary `mmc_host_ops->request` and optionally `request_atomic`/`post_req`.
- The host driver must call `mmc_hsq_finalize_request()` for request completion when HSQ is active.

## Integration Points
- Provides a CQE facade by setting `mmc->cqe_ops` and `mmc->cqe_private`.
- Completion passes through `mmc_cqe_request_done()` so the MMC block layer sees CQE-style completion.
- Recovery callbacks stop new dispatches during recovery and resume pumping afterward.
- PM callbacks can call the exported suspend/resume wrappers.

## Risks
- Only one request is dispatched to hardware at a time; queue-depth tuning affects upstream scheduling but not true parallel hardware execution.
- Correctness depends on host drivers finalizing exactly the active request; mismatches return false and leave queue state unchanged.
- The tag-linked list uses `tag_slot[]` and invalid sentinel values, so tag corruption can strand requests.
- `cqe_disable` waits up to 500 ms and only warns on timeout, leaving the queue enabled if it cannot idle.
- Retry work uses `hsq->mrq`; races with completion/recovery must remain guarded by the queue state assumptions.

## Test/Build Signals
- Build coverage requires MMC CQE symbols and any host that selects/uses HSQ.
- Runtime signals include warnings for failed dispatch returns, inability to stop the software queue, recovery halt behavior, and dynamic `mmc->hsq_depth` changes for 4 KiB write workloads.
