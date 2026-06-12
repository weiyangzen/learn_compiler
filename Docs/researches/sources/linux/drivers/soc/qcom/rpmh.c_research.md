# Research: sources/linux/drivers/soc/qcom/rpmh.c

## Purpose
`rpmh.c` implements the high-level RPMh client API used by devices to vote on Qualcomm RPMh resources. It packages commands, caches sleep/wake votes, sends active-only requests immediately through `rpmh-rsc.c`, supports batched writes, and flushes cached low-power votes when the RSC driver enters low power.

## Important APIs/Data Structures
Public APIs are `rpmh_write_async()`, `rpmh_write()`, `rpmh_write_batch()`, and `rpmh_invalidate()`. Internal structures are `struct cache_req`, which tracks one resource address with sleep and wake values, and `struct batch_cache_req`, which stores cached batch messages. `struct rpmh_request` and `struct rpmh_ctrlr` come from `rpmh-internal.h`.

`DEFINE_RPMH_MSG_ONSTACK` builds stack requests for synchronous paths. `get_rpmh_ctrlr()` finds the parent RSC driver's embedded controller through the client device's parent.

## Control Flow
`rpmh_write_async()` allocates a request, fills it, and calls `__rpmh_write()`. `rpmh_write()` builds a stack request with a completion, sends it, and waits up to ten seconds. `__rpmh_write()` caches every command in `rpmh_ctrlr.cache`; active-only requests are sent immediately with `rpmh_rsc_send_data()`, while sleep/wake requests complete locally and wait for a later flush.

`rpmh_write_batch()` accepts a zero-terminated array of command counts. Non-active batches are cached as `batch_cache_req` and sent during flush. Active batches send each request immediately and wait for all completions before freeing the combined allocation. `rpmh_flush()` runs during low-power entry with IRQs disabled: it tries `cache_lock`, invalidates stale TCS state, flushes cached batches, emits single sleep/wake commands for valid differing cached votes, clears dirty state, and writes next-wakeup data.

## Dependencies
The file depends on kernel completion, spinlocks, lists, atomics, waits, platform/device data, and RPMh public definitions from `<soc/qcom/rpmh.h>`. It relies on `rpmh-rsc.c` through internal functions declared in `rpmh-internal.h`.

## Integration Points
Consumer drivers call the exported RPMh APIs on devices whose parent is an RSC platform device. Active-only transactions integrate with the RSC interrupt completion path via `rpmh_tx_done()`. Sleep/wake vote caching integrates with RSC PM notifiers through `rpmh_flush()`. Batch invalidation lets clients discard old cached batch votes before sending replacements.

## Risks
`get_rpmh_ctrlr()` assumes the client device parent stores `struct rsc_drv`; misuse by devices outside the RSC hierarchy would break. Cache dirty logic only marks dirty after both sleep and wake values are known and changed; incomplete pairs are skipped during flush. Active batch timeout is hazardous because late completions would signal stack/heap completions that may have been freed, and the code explicitly warns about that case. Low-power flush uses `spin_trylock()` and can fail with `-EBUSY`, causing low-power entry to abort.

## Test/Build Signals
The file exports RPMh APIs with `EXPORT_SYMBOL_GPL`. Build coverage requires the public RPMh/TCS headers and the internal RSC implementation. Runtime signals are successful active `rpmh_write()` completions, no ten-second timeout warnings, correct sleep/wake votes programmed during low-power transitions, and expected behavior after `rpmh_invalidate()`. There are no direct unit tests in the file.
