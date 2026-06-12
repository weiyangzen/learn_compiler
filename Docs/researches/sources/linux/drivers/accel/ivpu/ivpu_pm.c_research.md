# Research: sources/linux/drivers/accel/ivpu/ivpu_pm.c

## Purpose
`ivpu_pm.c` owns IVPU power-management, autosuspend, hang detection, and recovery orchestration. It coordinates suspend/resume, warm-vs-cold firmware boot selection, device reset callbacks, job timeout monitoring, and duty-cycle throttling control.

## Important APIs/data structures
- Public entrypoints: system/runtime PM callbacks, `ivpu_rpm_get()`, `ivpu_rpm_put()`, reset prepare/done callbacks, `ivpu_pm_init()`, enable/disable helpers, recovery trigger, timeout detection, and DCT helpers.
- Recovery state is carried in `struct ivpu_pm_info` (defined elsewhere) through fields such as `reset_lock`, `reset_pending`, `reset_counter`, `engine_reset_counter`, `recovery_work`, `job_timeout_work`, and `dct_active_percent`.
- Module parameters: `disable_recovery`, `tdr_timeout_ms`, `inference_timeout_ms`.
- Uses boot-mode constants from `vpu_boot_api.h` to choose cold or warm boot.

## Control flow
- Cold-boot preparation resets command-queue state, IPC, firmware logging, reloads firmware, and sets the next boot mode to cold. Warm-boot preparation extracts the saved restore address from boot params and falls back to cold boot if none is available.
- `ivpu_resume()` powers hardware back up, enables the MMU, boots firmware, and falls back from warm to cold boot on failure.
- Recovery begins in `ivpu_pm_trigger_recovery()`, which sets `reset_pending`, diagnoses the failure, disables IRQs, and queues `recovery_work`. That work optionally emits a state dump and coredump, suspends the device, then performs reset completion and emits a uevent.
- Job timeout detection periodically polls engine heartbeat. If heartbeat stalls or exceeds the maximum retry budget, OS-scheduling mode forces full recovery, while HW-scheduling mode captures debug data and queues context-abort work.
- PM callbacks wrap these primitives: system suspend waits for idle, requests D0i3, suspends, and prepares warm boot; runtime suspend disables the MMU, optionally forces cold boot on non-idle or D0i3-prep failures, and runtime resume simply reuses `ivpu_resume()`.

## Dependencies
- Hardware/firmware lifecycle helpers from `ivpu_hw.h`, `ivpu_fw.h`, and `ivpu_ipc.h`.
- Recovery-related subsystems: `ivpu_job.h`, `ivpu_mmu.h`, `ivpu_ms.h`, `ivpu_coredump.h`, and `ivpu_fw_log.h`.
- PCI/runtime PM and reboot infrastructure from kernel PM headers.
- Tracepoints from `ivpu_trace.h`.

## Integration points
- Submission code depends on `ivpu_rpm_get()`/`put()` and timeout arming helpers.
- Recovery and engine-reset flows depend on `context_abort_work` and MMU/event handling from other IVPU modules.
- PCI error/reset handling uses `ivpu_pm_reset_prepare_cb()` and `ivpu_pm_reset_done_cb()`.
- Firmware protocol interactions include heartbeat queries, D0i3 entry, state dumps, and DCT enable/disable commands.

## Risks
- Recovery uses a mix of PM core state, driver state, and asynchronous workqueues; mistakes around `reset_pending` or `reset_lock` would produce hard-to-debug reentrancy bugs.
- Runtime suspend disables the MMU before checking idleness and before best-effort D0i3 entry. Failure handling must preserve enough state for the next cold boot.
- Warm boot depends on firmware-populated save/restore data in boot params; stale or missing values shift the device back to cold boot.
- Timeout policy differs by scheduling mode, so behavior under hangs changes significantly depending on firmware configuration.

## Test/build signals
- Build signal: this file ties together most IVPU subsystems and is a common point for link failures when interfaces drift.
- Runtime signals include PM tracepoints, error logs for suspend/resume failures, uevents on recovery, coredump generation, and reset/engine-reset counters.
- Important validation paths are: autosuspend/resume, system suspend/resume, heartbeat timeout handling in both scheduling modes, PCI reset callbacks, and DCT enable/disable requests.
