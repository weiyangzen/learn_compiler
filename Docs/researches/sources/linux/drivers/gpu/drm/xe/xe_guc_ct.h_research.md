# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_ct.h

## Purpose

This header declares the GuC Command Transport API and lightweight state helpers. It is the interface used by GuC clients to initialize CT, send messages, handle interrupts, stop/restart communication, and capture diagnostic state.

## Important APIs/Data Structures

- Lifecycle declarations: `xe_guc_ct_init_noalloc()`, `xe_guc_ct_init()`, `xe_guc_ct_init_post_hwconfig()`, `xe_guc_ct_enable()`, `xe_guc_ct_restart()`, `xe_guc_ct_disable()`, `xe_guc_ct_stop()`, `xe_guc_ct_flush_and_stop()`, runtime suspend/resume, and `xe_guc_ct_fast_path()`.
- Snapshot/print declarations: `xe_guc_ct_snapshot_capture()`, `xe_guc_ct_snapshot_print()`, `xe_guc_ct_snapshot_free()`, and `xe_guc_ct_print()`.
- State helpers: `xe_guc_ct_initialized()` and `xe_guc_ct_enabled()` read `ct->state` with `READ_ONCE`.
- `xe_guc_ct_irq_handler()` wakes waiters, queues the G2H worker, and invokes fast-path processing when CT is enabled.
- Send declarations cover nonblocking, locked, blocking send/recv, G2H-handler-safe send, and no-fail reset-path send/recv.
- `xe_guc_ct_queue_proc_time_jiffies()` reports a queue processing timeout based on CTB size.
- `xe_guc_ct_wake_waiters()` wakes CT waiters.

## Control Flow

Most behavior is implemented in `xe_guc_ct.c`. The inline IRQ handler is the key active path in this header: it ignores interrupts when CT is not enabled, otherwise wakes `ct->wq`, queues `ct->g2h_worker` on `ct->g2h_wq`, and runs fast-path G2H processing for latency-sensitive events.

## Dependencies

The header includes `xe_guc_ct_types.h` and forward-declares `struct drm_printer` and `struct xe_device`. It depends on CT state, waitqueue, and workqueue fields defined in the types header.

## Integration Points

GuC top-level IRQ handling calls `xe_guc_ct_irq_handler()`. GuC clients such as ADS, submission, HuC, relay, TLB invalidation, and capture use send APIs to issue firmware actions. Reset and PM code use stop/restart/suspend/resume helpers. Debug and devcoredump paths use snapshot APIs.

## Risks

Callers must use the correct send variant for context: only `xe_guc_ct_send_g2h_handler()` is safe from a G2H handler, and locked sends require `ct->lock` to already be held. `xe_guc_ct_enabled()` is a state snapshot, not a lifetime guarantee. Blocking send/recv requires response buffer capacity matching GuC CT maximum expectations.

## Test/Build Signals

Build validation ensures declarations match the implementation and type fields. Runtime signals include IRQ-to-worker scheduling, fast-path page fault/TLB/page reclaim handling, and successful CT send/recv command completion.
