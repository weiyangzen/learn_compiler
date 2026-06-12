# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/dispc-compat.c

## Purpose
This file provides a compatibility interrupt and synchronous enable/disable layer over the low-level DISPC driver. It multiplexes legacy ISR registrations, maintains DISPC IRQ enable masks, handles error interrupts by disabling/restarting affected pipelines, offers wait-for-IRQ helpers, and provides synchronous LCD/DIGIT manager enable and disable operations.

## Important APIs/Data Structures
- `struct omap_dispc_isr_data` records a legacy ISR callback, argument, and interrupt mask.
- `dispc_compat` stores the IRQ spinlock, error mask, up to eight registered ISR slots, pending error bits, error work item, and optional IRQ statistics state.
- Exported `omap_dispc_register_isr()` and `omap_dispc_unregister_isr()` manage callback slots and recompute `DISPC_IRQENABLE`.
- `dss_dispc_initialize_irq()` and `dss_dispc_uninitialize_irq()` initialize the compatibility IRQ layer around `dispc_request_irq()`.
- `dispc_mgr_enable_sync()` and `dispc_mgr_disable_sync()` provide blocking LCD/DIGIT manager output transitions.
- `omap_dispc_wait_for_irq_interruptible_timeout()` registers a temporary completion-based ISR and waits for a selected IRQ mask.

## Control Flow
Initialization sets IRQ-stat state when configured, initializes locks, resets ISR slots, builds the error mask based on detected DSS features, clears pending DISPC IRQ status, initializes error work, writes the combined IRQ enable mask, and requests the low-level DISPC IRQ.

The IRQ handler reads status and enable masks, rejects unrelated shared IRQs, optionally collects stats, logs errors, acknowledges and flushes the IRQ, copies registered ISR slots under lock, calls matching callbacks outside the lock, then handles unclaimed error bits by disabling those error interrupts and scheduling error work. The worker takes a runtime PM reference, disables underflowing overlays, restarts managers after sync-lost with video overlays disabled, disables managers on OCP error, then reenables the error bits.

Synchronous LCD disable registers a FRAMEDONE ISR, disables the manager, waits up to 100 ms, and unregisters. DIGIT enable ignores initial sync-lost by registering for both vsync and sync-lost until first even/odd vsync. DIGIT disable waits for FRAMEDONE when supported, or two vsyncs on older SoCs without TV framedone.

## Dependencies
- Low-level DISPC IRQ/status/control functions from `dispc.c`.
- Overlay and manager accessors plus enable/disable callbacks from the DSS compatibility layer.
- Feature queries from `dss_features.h`.
- Kernel IRQ, spinlock, completion, workqueue, delay, and debugfs/stat collection APIs.

## Integration Points
- Used by `apply.c` for GO/vsync/framedone progression and temporary IRQ waits.
- Owns the single `dispc_request_irq()` registration and exposes legacy multi-callback registration above it.
- Exposes debugfs IRQ statistics when `CONFIG_FB_OMAP2_DSS_COLLECT_IRQ_STATS` is enabled.
- Calls overlay and manager disable/enable methods to recover from FIFO underflow, sync lost, and OCP errors.

## Risks
- Only eight ISR slots are available; callers receive `-EBUSY` if exhausted.
- Error recovery is intentionally disruptive: underflow disables overlays, sync-lost disables video overlays and restarts output, and OCP error disables all managers.
- IRQ callbacks are invoked after a snapshot copy, so unregistering during an IRQ cannot prevent a callback already copied for that IRQ.
- Synchronous waits use fixed 100 ms timeouts and may log errors on slow or missing hardware events.
- Recomputing IRQ enable masks under the compatibility lock requires all users to register/unregister correctly or interrupts can remain disabled/enabled unexpectedly.

## Test and Build Signals
- Build coverage is unconditional with the DSS compatibility object and optional IRQ stats under `CONFIG_FB_OMAP2_DSS_COLLECT_IRQ_STATS`.
- Runtime tests should register multiple ISRs, reject duplicates, wait for vsync/framedone IRQs, and validate unregister behavior.
- Fault-injection or hardware stress should exercise FIFO underflow, sync-lost, and OCP error recovery paths and confirm IRQ masks are restored afterward.
