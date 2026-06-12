# Research: sources/linux/drivers/s390/char/tape_core.c

## Purpose
`tape_core.c` is the generic core for s390 channel-attached tape devices. It owns tape device allocation, state transitions, minor assignment, sysfs attributes, request queueing, synchronous/asynchronous I/O execution, interrupt dispatch, online/offline/remove handling, and module-level initialization of the tape stack.

## Important APIs/Data Structures
Global state includes `tape_device_list`, `tape_device_lock`, `TAPE_DBF_AREA`, `tape_state_verbose[]`, and `tape_op_verbose[]`. Sysfs attributes expose medium state, first minor, state, current operation, and block size. Core exported APIs include `tape_generic_probe()`, `tape_generic_online()`, `tape_generic_offline()`, `tape_generic_remove()`, `tape_alloc_request()`, `tape_free_request()`, `tape_do_io()`, `tape_do_io_async()`, `tape_do_io_interruptible()`, `tape_cancel_io()`, `tape_mtop()`, and state/medium setters.

## Control Flow
Probe allocates a `struct tape_device`, creates the sysfs group, stores driver data, and installs the ccw interrupt handler. Online attaches a discipline, calls discipline setup, assigns a pair of minors, creates character frontend devices, and marks the drive unused. Offline only succeeds from idle states, then removes frontend devices, calls discipline cleanup, releases the module, and clears medium state. Remove handles disappearing devices by transitioning to not-operational state and either cleaning up idle devices or failing all queued requests.

Request submission takes the ccw device lock, validates tape state against the operation, takes a device reference, queues or starts the request with `ccw_device_start()`, and handles `-EBUSY` by delayed work. Synchronous paths wait on the device wait queue through callbacks. Interrupts save residual/status, handle deferred start errors and long-busy resumes, update generic online flags, delegate sense interpretation to the discipline, and map `TAPE_IO_*` outcomes to complete, retry, cancel, or long-busy timer behavior.

## Dependencies
The core depends on s390 ccw devices, debug feature, workqueues, timers, spinlocks, Linux device/sysfs APIs, IDAL allocation helpers, the tape class/frontend, the proc reporter, and the 3490 discipline initialization.

## Integration Points
`tape_3490.c` registers the ccw driver but uses this file for probe/remove and online/offline. `tape_char.c` uses open/release/request/ioctl helpers. `tape_std.c` builds requests executed by this core. `tape_proc.c` and sysfs attributes inspect shared device state. Module init sequences proc, class, char frontend, and 3490 backend setup.

## Risks
The request queue mixes interrupt, delayed work, timer, and process contexts under the ccw device lock; races can leak references or double-complete requests. Long-busy handling holds a device reference until the timer or unsolicited ready interrupt resumes work. State checks in `__tape_start_request()` define which operations are allowed during init or normal use. Removal while in use completes all queued requests with `-EIO`, so callbacks must tolerate device teardown.

## Test/Build Signals
Build signals include successful linkage of all exported tape symbols and module init calls. Runtime signals include sysfs attributes on ccw tape devices, stable minor assignment in pairs, successful online/offline transitions, no stale requests after detach, synchronous waits waking on completion, interrupt-driven retries and cancels working, and clean module unload after unregistering the 3490 driver, char frontend, class, proc entry, and debug area.
