# Research: sources/linux/drivers/gpu/drm/msm/disp/msm_disp_snapshot.c

## Purpose
`msm_disp_snapshot.c` provides asynchronous and synchronous display devcoredump snapshot capture for MSM KMS. It allocates snapshot state, serializes capture with a mutex, optionally prints captured state to the console, and publishes the snapshot through Linux `dev_coredumpm()`.

## Important APIs/Data Structures
The exported APIs are `msm_disp_snapshot_state_sync()`, `msm_disp_snapshot_state()`, `msm_disp_snapshot_init()`, and `msm_disp_snapshot_destroy()`. The file uses `struct msm_disp_state` as the captured payload and `kms->dump_worker`, `kms->dump_work`, and `kms->dump_mutex` from `struct msm_kms`. The local `disp_devcoredump_read()` formats the saved state into a coredump read buffer.

## Control Flow
Initialization creates the dump mutex, starts a named kthread worker, and initializes work to `_msm_disp_snapshot_work()`. `msm_disp_snapshot_state()` queues work on the KMS dump worker. The worker locks the dump mutex, calls the synchronous capture helper, unlocks, optionally prints to the kernel log, and submits the state to devcoredump with `msm_disp_state_free()` as the release callback. The synchronous helper allocates and initializes `msm_disp_state`, sets device pointers and block list, then calls `msm_disp_snapshot_capture_state()`.

## Dependencies
The file depends on Linux kthread workers, mutexes, devcoredump, DRM printer support, and the snapshot utility functions declared in `msm_disp_snapshot.h`. It also assumes `struct msm_kms` carries dump worker fields.

## Integration Points
MSM display drivers can call `msm_disp_snapshot_state()` after a fault or diagnostic trigger. `dev_coredumpm()` exposes the formatted state to userspace. Snapshot capture itself is delegated to `msm_disp_snapshot_util.c`, which walks DP, DSI, and KMS-specific snapshot callbacks.

## Risks
`msm_disp_snapshot_init()` logs worker creation failure but returns success, so later queueing must tolerate an error-valued worker pointer in practice. Devcoredump ownership means the snapshot state must not be reused after submission. The synchronous helper requires `dump_mutex` to be held; violating that can race capture and coredump publication.

## Test/Build Signals
Runtime validation includes triggering a display snapshot, reading a devcoredump, confirming the state is freed once, and destroying the worker cleanly on driver teardown. Build coverage requires `CONFIG_DEV_COREDUMP` stubs or full support and kthread worker APIs.
