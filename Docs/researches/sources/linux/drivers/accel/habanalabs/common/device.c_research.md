# Research: sources/linux/drivers/accel/habanalabs/common/device.c

## Purpose
This file is the common device-lifecycle and reset-management core for Habanalabs. It owns device initialization/finalization, DMA helper wrappers, mmap and file-private release plumbing, late-init and heartbeat scheduling, reset orchestration, process eviction during hard reset, notifier delivery, and capture of hardware/firmware fault information.

## Important APIs/data structures
- `struct hl_device`: central device object whose fields are populated and manipulated throughout this file, including reset state, queue structures, interrupt objects, kernel context, debugfs state, and captured error info.
- DMA helpers: `hl_asic_dma_alloc_*`, `hl_asic_dma_pool_*`, `hl_cpu_accessible_dma_pool_alloc/free()`, `hl_dma_map_sgtable_caller()`, and `hl_dma_unmap_sgtable_caller()` wrap ASIC or generic DMA services and emit tracepoints.
- Lifecycle entrypoints: `hl_device_init()` and `hl_device_fini()`.
- Reset entrypoints: `hl_device_reset()` and `hl_device_cond_reset()`.
- Power-management hooks: `hl_device_suspend()` and `hl_device_resume()`.
- Notification helpers: `hl_notifier_event_send()` and `hl_notifier_event_send_all()`.
- Utility/control helpers: `hl_device_utilization()`, `hl_device_set_debug_mode()`, `hl_device_status()`, `hl_rreg()`, `hl_wreg()`, and IRQ-affinity helpers.
- Error-capture helpers: `hl_capture_page_fault()`, `hl_handle_critical_hw_err()`, `hl_handle_fw_err()`, `hl_capture_engine_err()`, `hl_handle_razwi()`, and `hl_eq_cpld_shutdown_event_handle()`.

## Control flow
- `hl_device_init()` is the primary bring-up path. It begins with `device_early_init()`, allocates user-interrupt structures and timestamp free-node pools, calls ASIC `sw_init`, initializes multi-CS completion slots, creates hardware queues, allocates and initializes completion queues, allocates the shadow CS queue, initializes the event queue, initializes MMU software state, allocates the kernel context, initializes debugfs bookkeeping, initializes the kernel context, initializes the CB pool, and initializes the decoder subsystem.
- After those software structures exist, `hl_device_init()` enables the device enough to communicate with firmware, runs ASIC `hw_init`, verifies liveness with `test_queues`, runs `device_late_init()`, initializes VM state, registers the DRM device and extra character/sysfs/debugfs interfaces, optionally sets max power, initializes hwmon, schedules heartbeat work, enables firmware events, and finally marks `init_done=true`.
- `hl_device_init()` deliberately supports an “expose interfaces on error” branch after several subsystems are ready. If hardware init or later stages fail, it can still register devices/debugfs to aid diagnosis while keeping the device disabled.
- `hl_device_fini()` competes with reset work. It first marks `device_fini_pending`, waits for any reset in progress to finish or times out, cancels watchdog reset work, disables PCI access from firmware, marks the device disabled, flushes in-flight critical sections, tears down hwmon, rolls back command submissions and pending waits via `cleanup_resources()`, kills user and control-device processes, tears down CB pool, stops hardware, releases kernel context, frees decoder, VM, MMU, EQ, shadow CS queue, completion queues, user-interrupt pools, hardware queues, ASIC software state, early-init state, registered interfaces, and debugfs bookkeeping.
- `hl_device_reset()` is the core reset state machine. It normalizes reset mode, rejects impossible cases, serializes through `reset_info.in_reset`, handles watchdog/hard-reset scheduling, optionally delays, records reset cause, disables PCI access from firmware, marks the device disabled, flushes critical sections, and for externally-triggered hard reset offloads the real reset to `device_reset_work`.
- Once in the active reset path, `hl_device_reset()` calls `cleanup_resources()`, and for hard reset waits for open processes to die after rollback. It then runs ASIC `hw_fini`, resets queues and completion queues, resets context-switch tokens, and if hard reset reinitializes MMU, recreates the kernel context, re-enables communication, refreshes preboot security state, runs ASIC `hw_init`, verifies idle state and queue liveness, performs late init / VM init or compute-reset late init depending on reset mode, scrubs device memory, updates reset counters, restarts heartbeat, and re-enables firmware events.
- If compute reset fails, the function escalates into the hard-reset path. If hard reset fails, it leaves the device disabled and marks the device unusable.
- `hl_device_cond_reset()` decides whether a reset should happen immediately or be postponed behind the device-release watchdog. If a user compute context with notifier registration exists, it schedules delayed watchdog reset work, sends notifier events immediately, and aborts current waits so user space can release the device before reset. Otherwise it performs an immediate hard reset.
- Suspend/resume follow a simpler subset: suspend sets `in_reset`, marks the device disabled, flushes critical sections, calls ASIC suspend, and powers down PCI; resume powers PCI back up, resumes ASIC state, clears `in_reset`, and performs a hard reset to rebuild runtime state.
- Heartbeat and error-capture helpers update captured diagnostics and may feed reset/notifier behavior. The EQ heartbeat path only marks receipt and timestamps; the actual heartbeat worker is scheduled elsewhere in the file.

## Dependencies
- Calls into `context.c` for kernel/user context handling through `hl_ctx_init()`, `hl_ctx_put()`, and `hl_get_compute_ctx()`.
- Calls into `command_submission.c` for `hl_multi_cs_completion_init()`, `hl_cs_rollback_all()`, `hl_abort_waiting_for_cs_completions()`, and pending-interrupt cleanup.
- Calls into `debugfs.c` for device debugfs bookkeeping init/fini and published node creation.
- Calls into `decoder.c` for `hl_dec_init()`, `hl_dec_fini()`, and indirectly for per-context decoder shutdown during context teardown.
- Depends heavily on ASIC callback vectors in `hdev->asic_funcs` for early init, software init, hardware init/fini, suspend/resume, late init, queue tests, event enablement, MMIO bar handling, DMA backends, and device-specific error/reset operations.
- Integrates with DRM accel registration, PCI power management, Linux workqueues, eventfd, tracepoints, DMA APIs, and NUMA/IRQ-affinity helpers.

## Integration points
- Driver bring-up and removal: `hl_device_init()` and `hl_device_fini()` are the common anchors around all other subsystem init/fini.
- Reset and fault handling: firmware faults, decoder abnormal interrupts, TDR, heartbeat failure, and explicit management actions ultimately converge on `hl_device_reset()` or `hl_device_cond_reset()`.
- User notification: `hl_notifier_event_send_all()` is the common bridge to per-file `eventfd` notification.
- Memory, queue, and debug subsystems are all staged from here, making this file the dependency hub for subsystem ordering.
- The file also supplies commonly-used DMA and MMIO helper APIs that the rest of the driver can call without repeating tracepoint or device-specific backend logic.

## Risks
- Reset ordering is complex and highly stateful. Flags such as `in_reset`, `in_compute_reset`, `hard_reset_pending`, watchdog state, and scheduled hard-reset escalation interact across worker threads and ioctl paths; subtle races can leave the device wedged or reset twice.
- Hard reset deliberately kills user processes after CS rollback. Any teardown path that still requires user cooperation after that point is fragile.
- The initialization flow allows some failure modes to expose debug interfaces while the device remains disabled. That is useful for diagnostics but increases the number of partially-initialized states that other code must tolerate.
- `hl_device_fini()` calls `hw_fini()` twice in succession when the CPLD is not shut down: once unconditionally and once again under the `!cpld_shutdown` branch. That may be intentional defensive behavior, but it is a notable teardown edge to verify because repeated hardware-finalization calls can be risky.
- `hl_capture_user_mappings()` assumes the single active compute context model when collecting page-fault context, mirroring the same scalability limitation seen in `context.c`.

## Test/build signals
- The file emits detailed logs for initialization stage failures, reset escalation, open-process eviction, idle-state validation after reset, queue liveness tests, and unusable-device terminal states. Those logs are the main signal for lifecycle testing.
- Useful functional coverage areas are: cold init success, partial-init failure with exposed interfaces, compute reset success, compute-reset failure escalating to hard reset, watchdog-delayed reset, suspend/resume, and device removal while reset is active.
- Compile-time sensitivity is high because this file touches almost every shared subsystem and many ASIC callback slots. Interface drift in queue, VM, MMU, debugfs, decoder, or notifier structures will surface here quickly.
