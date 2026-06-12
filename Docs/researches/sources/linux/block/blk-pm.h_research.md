# Research: sources/linux/block/blk-pm.h

## Purpose
Defines small inline helpers for block-layer runtime PM checks in the request fast path, with `CONFIG_PM` and non-PM fallbacks.

## Important APIs/data structures
The exported interface here is just `blk_pm_resume_queue()` and `blk_pm_mark_last_busy()`. They inspect `struct request_queue` PM state (`q->dev`, `blk_queue_pm_only(q)`, `q->rpm_status`) and `struct request` flags (`RQF_PM`).

## Control flow
With `CONFIG_PM`, `blk_pm_resume_queue()` first allows the request if the queue has no PM-managed device or is not PM-only. If the request is itself a PM request and the queue is not fully suspended, it is also allowed immediately. Otherwise it triggers `pm_request_resume()` and returns `0` so the caller knows the queue is not yet available. `blk_pm_mark_last_busy()` updates runtime-PM activity timestamps for non-PM requests. Without `CONFIG_PM`, both helpers collapse to no-op/always-allow behavior.

## Dependencies
Depends on `linux/pm_runtime.h` and block core queue/request definitions made visible through including contexts. It relies on runtime PM status constants like `RPM_SUSPENDED`.

## Integration points
This header is consumed by the blk-mq core completion and queue-entry logic to integrate request processing with runtime PM state. It complements the longer suspend/resume helpers in `blk-pm.c`.

## Risks
These helpers sit on the fast path, so even small semantic changes can alter which requests are allowed during suspend transitions. The distinction between PM requests and ordinary requests is critical: mishandling `RQF_PM` could deadlock device resume or admit traffic while the queue is supposed to be blocked.

## Test/build signals
Build signals come from `CONFIG_PM` / non-`CONFIG_PM` compilation. Runtime validation is indirect: suspendable block devices should resume when normal I/O arrives and should keep activity timestamps current for autosuspend heuristics.
