# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_ct.c

## Purpose

This file implements GuC Command Transport communication. It allocates and registers host-to-GuC and GuC-to-host CT buffers, manages CT state, sends HXG actions, receives and dispatches G2H events/responses, tracks blocking request fences, handles flow control and dead-channel diagnostics, supports runtime PM transitions, and captures CT snapshots.

## Important APIs/Data Structures

- Initialization/lifecycle APIs: `xe_guc_ct_init_noalloc()`, `xe_guc_ct_init()`, `xe_guc_ct_init_post_hwconfig()`, `xe_guc_ct_enable()`, `xe_guc_ct_restart()`, `xe_guc_ct_disable()`, `xe_guc_ct_stop()`, `xe_guc_ct_flush_and_stop()`, runtime suspend/resume.
- Send APIs: `xe_guc_ct_send()`, `xe_guc_ct_send_locked()`, `xe_guc_ct_send_g2h_handler()`, `xe_guc_ct_send_recv()`, and `xe_guc_ct_send_recv_no_fail()`.
- Receive APIs are internal: `g2h_read()`, `parse_g2h_msg()`, `process_g2h_msg()`, `receive_g2h()`, `g2h_worker_func()`, and `xe_guc_ct_fast_path()`.
- Snapshot/debug APIs: `xe_guc_ct_snapshot_capture()`, `xe_guc_ct_snapshot_print()`, `xe_guc_ct_snapshot_free()`, and `xe_guc_ct_print()`.
- `struct g2h_fence` tracks blocking request completion by CT fence sequence.
- Debug-only dead CT state captures GuC log and CTB snapshots.

## Control Flow

Noalloc init sets mutexes, spinlocks, waitqueues, xarray, workers, safe-mode polling, and debug-dead tracking. Full init allocates GGTT-pinned BOs for H2G and G2H CTBs. Post-hwconfig may reinitialize H2G in VRAM on dGPU.

Enable/start zeroes CTB BOs, initializes descriptors and local ring metadata, self-configures descriptor/buffer addresses and sizes through MMIO KLVs, sends CT enable control, transitions state to enabled, wakes waiters, and starts safe-mode polling if MSI is unavailable. Restart skips registration and resets local/buffer state after reset.

The send path serializes on `ct->lock`, checks CT state, reserves H2G and expected G2H credit, writes CT/HXG headers and payload into the circular H2G buffer, updates tail, notifies GuC, and retries flow control by waiting for H2G consumption or processing G2H messages. Blocking send/recv stores a stack fence in `fence_lookup`, waits for G2H completion, handles retry/failure/cancel/timeout, and removes the fence safely under lock.

The receive path runs from IRQ-triggered worker, safe-mode worker, or fast path. It reads G2H circular-buffer messages under `fast_lock`, validates origin/type, completes fences for responses, releases credits for selected events, dispatches events to submission, page fault, TLB invalidation, page reclaim, capture, relay, SR-IOV, crash, and test handlers, and kicks GT reset on protocol corruption.

## Dependencies

The file depends on GuC CT/HXG ABI headers, BO/GGTT mapping, GuC MMIO self-config, PM runtime, workqueues, xarrays, waitqueues, tracing, page fault/reclaim, TLB invalidation, submission, relay, SR-IOV PF/VF handlers, devcoredump, GuC log snapshots, fault injection, and Kunit static stubs.

## Integration Points

`xe_guc.c` enables CT after firmware load and routes interrupts to `xe_guc_ct_irq_handler()`. Most GuC subsystems send actions through CT. CT dispatch is the inbound event nexus for scheduler completions, context resets, capture notifications, memory CAT errors, page faults, TLB invalidations, page reclaim, SR-IOV relay/control, and crash notifications.

## Risks

Ring-buffer head/tail accounting, reserved G2H credits, and memory barriers are critical. A stale stack-allocated `g2h_fence` can become a UAF without the timeout serialization used here. Flow-control deadlock triggers reset. Fast-path processing must only handle safe events under spinlock/IRQ constraints. Runtime PM callbacks are special because CT may be needed while normal mem-access references are unavailable. Debug CT dumps are suppressed during fault injection to avoid excessive output.

## Test/Build Signals

`xe_guc_ct_init_noalloc()`, `xe_guc_ct_init()`, and `xe_guc_ct_send_recv()` allow error injection; `xe_guc_ct_send_recv()` has a Kunit static-stub redirect. Runtime signals include CT enable logs, tracepoints for H2G/G2H and flow control, CT snapshot output, dead-CT coredump-style logs, and successful processing of G2H events without protocol errors.
