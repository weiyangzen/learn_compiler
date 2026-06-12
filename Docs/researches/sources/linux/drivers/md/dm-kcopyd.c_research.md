# Research: sources/linux/drivers/md/dm-kcopyd.c

## Purpose

This file implements `dm-kcopyd`, an asynchronous copy and zeroing service for Device Mapper targets. A client can copy one source region to one or more destination regions, or zero destinations, and receive a callback after the operation completes, with support for job splitting, per-client reserved pages, throttling, and sequential writes for zoned devices.

## Important APIs/Data Structures

- `struct dm_kcopyd_client` owns reserved pages, a `dm_io_client`, a job mempool, a per-client workqueue, four protected job lists, optional throttle state, and a job-count waitqueue used during destruction.
- `struct kcopyd_job` describes one copy/zero operation or sub-job: operation type, source region, destination regions, page list, callback, error state, split-job progress, sequential write offset, and master-job linkage.
- Public APIs are `dm_kcopyd_client_create()`, `dm_kcopyd_client_destroy()`, `dm_kcopyd_client_flush()`, `dm_kcopyd_copy()`, `dm_kcopyd_zero()`, `dm_kcopyd_prepare_callback()`, and `dm_kcopyd_do_callback()`.
- Module-level setup uses `dm_kcopyd_init()` and `dm_kcopyd_exit()` to create and destroy the `kcopyd_job` slab cache and initialize the shared zero page list.
- Throttling is implemented through `io_job_start()` and `io_job_finish()` using `struct dm_kcopyd_throttle`, jiffies-period accounting, and a global `throttle_spinlock`.

## Control Flow

- Client creation initializes job lists, mempool, workqueue, reserved page pool sized from `kcopyd_subjob_size_kb`, an internal `dm_io_client`, and the destroy waitqueue.
- `dm_kcopyd_copy()` allocates one master job plus split-job storage from the mempool, copies source/destination descriptors, detects zoned destinations that require sequential writes, configures read-copy or zero-write mode, and either dispatches the job directly or splits it into `SPLIT_COUNT` sub-jobs.
- Zeroing is a wrapper around copy with `from == NULL`. If every destination supports write zeroes, jobs use `REQ_OP_WRITE_ZEROES`; otherwise they write from a circular zero page list.
- Jobs move through four lists under `job_lock`: `pages_jobs` need page allocation, `io_jobs` are ready for `dm_io()`, `complete_jobs` run callbacks and free resources, and `callback_jobs` are externally prepared callbacks that should run on the kcopyd worker.
- `do_work()` is the central worker. It first moves callback jobs to the completion list, then processes completions, then page allocation, then I/O dispatch under a block plug.
- Read I/O completion changes the job operation to write and queues it back to `io_jobs`; write completion queues final completion. Errors set `read_err` or `write_err` unless `DM_KCOPYD_IGNORE_ERROR` allows continued split dispatch.
- Split-job completion updates the master job error state and progress under a mutex, redispatches the sub-job with the next chunk if work remains, and completes the master only after all sub-jobs drain.
- Client destruction waits until `nr_jobs` reaches zero, asserts all lists are empty, then destroys the workqueue, `dm_io_client`, reserved pages, mempool, and client object.

## Dependencies

- `dm_io()` is the underlying I/O engine for both reads and writes, using `DM_IO_PAGE_LIST` memory.
- Device Mapper headers define `dm_kcopyd_client`, `dm_kcopyd_throttle`, `dm_io_region`, flags such as `DM_KCOPYD_WRITE_SEQ`, and callback types.
- Linux kernel infrastructure includes workqueues, mempools, highmem pages, page lists, block request operations, atomics, spinlocks, mutexes, waitqueues, module parameters, and zoned block-device detection.
- Block-layer helpers expose write-zeroes support and zoned-device behavior.

## Integration Points

- DM targets that need background region migration, mirror resynchronization, snapshot copying, cache movement, or metadata-assisted zeroing can create a kcopyd client and submit copy/zero jobs.
- The service reports errors through the callback as a boolean read error and a per-destination write error bitmask.
- The `dm_kcopyd_throttle` pointer lets a target or policy layer limit copy bandwidth by controlling allowed I/O duty cycle.
- `dm_kcopyd_prepare_callback()` and `dm_kcopyd_do_callback()` let callers marshal callbacks onto the kcopyd worker thread even when no copy I/O is needed.
- Zoned block destinations integrate through automatic sequential-write enforcement; when any destination is zoned, ignore-error behavior is disabled because ordered writes must stop after errors.

## Risks

- Job-list ordering is correctness-sensitive. Completion must run before page allocation because completed jobs return pages needed by blocked page jobs.
- Sequential write mode relies on `master_job->write_offset` and `pop_io_job()` choosing only the next write chunk; bad ordering would violate zoned-device constraints.
- Error handling differs by flag and operation. Ignoring errors can continue split jobs, but sequential write mode clears that flag to avoid writing past failed chunks.
- Reserved page accounting must remain balanced. `client_free_pages()` asserts all reserved pages are free, so leaked page lists or in-flight jobs will break destruction.
- Throttling uses global accounting and sleeps in `io_job_start()`; changing sleep limits or period decay can create throughput overshoot or stalls.
- The disabled `kcopyd_cancel()` stub shows cancellation is not implemented in this file, so clients should not assume submitted work can be aborted.

## Test/Build Signals

- Build signal: `dm_kcopyd_init()` must create the job cache sized for one master plus `SPLIT_COUNT` sub-jobs, and exported symbols must link for DM targets that use kcopyd.
- Functional tests should cover small and split copies, multiple destinations, zeroing with and without write-zeroes support, read errors, per-destination write errors, ignore-error mode, and callback-only jobs.
- Zoned-device tests should verify writes are issued in source-order chunks and stop correctly on errors.
- Resource tests should exercise low-memory page allocation fallback to reserved pages and client destruction waiting for all jobs.
- Runtime signals include callback error arguments, destroy-time list assertions, throttled throughput behavior, and `dm_io()` region error propagation.
