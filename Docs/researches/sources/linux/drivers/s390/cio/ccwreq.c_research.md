# Research: sources/linux/drivers/s390/cio/ccwreq.c

## Purpose
`ccwreq.c` implements the common I/O helper for internal ccw device requests. It starts channel programs, retries them, switches paths when needed, handles interrupts and timeouts, performs basic sense processing, and reports completion through a request callback.

## Important APIs/Data Structures
The public APIs are `lpm_adjust()`, `ccw_request_start()`, `ccw_request_cancel()`, `ccw_request_handler()`, `ccw_request_timeout()`, and `ccw_request_notoper()`. They operate on `cdev->private->req`, a `struct ccw_request` containing the channel program, logical path mask, retry counts, timeout, callback, filter/check hooks, cancellation flag, and final/request-specific return codes.

## Control Flow
`ccw_request_start()` initializes path mask, retry count, cancel/done flags, and starts the request. `ccwreq_do()` loops while paths remain, starts I/O with `cio_start()`, installs a timeout on success, switches paths on permanent path errors, clears temporary improper status, and stops with an error once retries and paths are exhausted. Cancellation marks the request canceled and issues `cio_clear()`.

Interrupt handling accumulates status and basic sense through `ccwreq_status()`, optionally lets the caller filter the status, logs non-running errors, and maps outcomes to complete, restart, next path, or final error. Completion disables timeout, clears accumulated IRB state, applies driver return-code override if present, and invokes the callback once. Timeout logs affected CHPIDs, switches path or records `-ETIME`, and clears the subchannel. Not-operational stops with `-ENODEV`.

## Dependencies
The file depends on s390 ccw device internals, subchannel access, `cio_start()`, `cio_clear()`, status accumulation and sense helpers, ccw timeout support, CIO debug tracing, and driver unit-check callbacks.

## Integration Points
CIO device setup and recovery paths use this helper for bounded internal channel programs. Driver-specific hooks can influence unit-check handling, filter intermediate status, and validate successful completion through `req->check`. The request callback reports final status to the initiating code.

## Risks
Path-mask handling is subtle, especially single-path mode where the mask pattern retries all paths twice to tolerate link flapping. Timeout and interrupt paths must stop the request exactly once. Basic sense data can redirect recovery through driver callbacks; incorrect `uc_handler`, `filter`, or `check` behavior can cause unnecessary retries or wrong path removal. Cancellation returns before the clear interrupt completes, so callers must be prepared for later callback behavior.

## Test/Build Signals
Build coverage requires CIO internal headers and ccw request definitions. Runtime signals include successful completion callbacks, retries on temporary errors, path switching on `IO_PATH_ERROR`, timeout warnings with CHPID data, cancellation producing a final error, not-operational stopping with `-ENODEV`, and no duplicate callbacks under racing interrupt/timeout/cancel paths.
