# Research: sources/linux/drivers/md/dm-vdo/flush.h

## Purpose
`flush.h` exposes the VDO flush subsystem interface and the lightweight `vdo_flush` request object used by `flush.c`.

## Important APIs/Data Structures
- `struct vdo_flush` contains a `vdo_completion`, a `bio_list` of covered flush bios, a `vdo_waiter` link, and the assigned flush generation.
- `struct flusher` is opaque to callers.
- APIs cover lifecycle, thread discovery, completion advancement, diagnostics, launch, drain, and resume: `vdo_make_flusher()`, `vdo_free_flusher()`, `vdo_get_flusher_thread_id()`, `vdo_complete_flushes()`, `vdo_dump_flusher()`, `vdo_launch_flush()`, `vdo_drain_flusher()`, and `vdo_resume_flusher()`.

## Control Flow
The header defines the boundary: callers create one flusher per VDO instance, launch flushes when block-layer flush/FUA work arrives, periodically call completion advancement from relevant logical-zone activity, and use drain/resume during suspend-like administrative transitions.

## Dependencies
It depends on local funnel workqueue, VDO types, VIO declarations, and wait queue primitives. The `bio_list` and completion fields tie this interface to kernel block IO and VDO asynchronous completion processing.

## Integration Points
VDO core setup/teardown uses the lifecycle APIs; block IO paths call `vdo_launch_flush()`; logical-zone or packer activity calls `vdo_complete_flushes()`; administrative state transitions call drain/resume. Consumers do not need visibility into `struct flusher` internals.

## Risks
- `struct vdo_flush` is exposed because it is embedded in completion/wait machinery; external code should not mutate its fields except through `flush.c` flow.
- Thread-affinity expectations are not enforceable by the header alone.
- Missing `__must_check` propagation on `vdo_make_flusher()` would make startup failures easy to miss.

## Test/Build Signals
Build signals include compile-time type compatibility with `vdo_completion`, `bio_list`, and `vdo_waiter`. Behavioral tests should exercise public launch/drain/resume calls through the implementation rather than constructing `vdo_flush` manually.
