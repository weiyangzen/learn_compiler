# Research: sources/linux/include/linux/blk-pm.h

## Purpose
`blk-pm.h` declares the block layer runtime power management hooks used to coordinate request queues with device suspend and resume. It allows queue state to be prepared before PM transitions and restored afterward.

## Important APIs/Data Structures
- Forward declarations: `struct device` and `struct request_queue`.
- PM-enabled API: `blk_pm_runtime_init()`, `blk_pre_runtime_suspend()`, `blk_post_runtime_suspend()`, `blk_pre_runtime_resume()`, and `blk_post_runtime_resume()`.
- PM-disabled stub: `blk_pm_runtime_init()` compiles to a no-op when `CONFIG_PM` is disabled.

## Control Flow
When PM is enabled, a driver initializes runtime PM for a queue/device pair, calls pre-suspend to prepare or block queue activity, and calls post-suspend with the suspend result. Resume has matching pre/post hooks. When PM is disabled, only initialization remains as a no-op and suspend/resume declarations are absent.

## Dependencies
This header intentionally uses only forward declarations to avoid pulling in the full block or device headers. Implementations depend on `struct request_queue`, device runtime PM state, and block queue gating.

## Integration Points
`blkdev.h` has `CONFIG_PM` fields in `struct request_queue`, and `blk-crypto-profile.h` can attach a `struct device` for runtime-resumed inline crypto operations. Block drivers use these hooks in device runtime PM callbacks.

## Risks
Misordered pre/post calls can leave a queue stuck in PM-only state or allow I/O while hardware is suspended. Callers must build conditionally because most functions do not exist in non-PM builds. Error propagation from `blk_pre_runtime_suspend()` and `blk_post_runtime_suspend()` must be respected.

## Test/Build Signals
Build with and without `CONFIG_PM`. Runtime signals include suspend/resume stress without hung queues, no I/O submitted to suspended hardware, and successful recovery from failed runtime suspend attempts.
