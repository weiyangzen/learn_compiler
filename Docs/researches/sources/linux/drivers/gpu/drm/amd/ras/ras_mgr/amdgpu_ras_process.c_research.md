# Research: sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_process.c

## Purpose

This file coordinates AMDGPU RAS event processing around interrupts, bad-page retirement, and GPU reset. It adapts rascore event requests to AMDGPU reset/recovery state and manages a delayed work item that retires bad pages.

## Important APIs/Data Structures

- `ras_process_retire_page_dwork()` is the delayed work callback that calls `ras_umc_handle_bad_pages()`.
- Lifecycle helpers `amdgpu_ras_process_init()` and `amdgpu_ras_process_fini()` initialize completion state and delayed work.
- Interrupt helpers include `amdgpu_ras_process_handle_umc_interrupt()`, `amdgpu_ras_process_handle_unexpected_interrupt()`, and `amdgpu_ras_process_handle_consumption_interrupt()`.
- Reset coordination helpers include `amdgpu_ras_process_begin()`, `amdgpu_ras_process_end()`, `amdgpu_ras_process_pre_reset()`, and `amdgpu_ras_process_post_reset()`.
- Constants `RAS_MGR_RETIRE_PAGE_INTERVAL` and `RAS_EVENT_PROCESS_TIMEOUT` define scheduling and reset wait timing.

## Control Flow

- UMC interrupts enqueue a rascore interrupt request with `ras_process_add_interrupt_req(..., true)`.
- Unexpected interrupts mark FED state and request a mode1 GPU reset through `amdgpu_ras_mgr_reset_gpu()`.
- Poison-consumption interrupts build a `ras_event_req`, retrieve the next poison-consumption sequence number, deduplicate stale FIFO entries, and queue processing through rascore.
- Pre-reset pauses event submission, waits for in-flight RAS processing completion, and flushes bad-page work; post-reset resumes processing and schedules immediate retirement.
- The delayed retirement work skips RMA devices, delays during reset/recovery, and reschedules itself when bad-page handling succeeds.

## Dependencies

- Depends on AMDGPU reset/recovery state, SR-IOV hooks, RAS manager context, rascore process APIs, UMC bad-page handling, and sequence-number FIFOs.
- Uses Linux delayed work and completions.
- Depends on `struct ras_ih_info` and `struct ras_event_req` data contracts.

## Integration Points

- Called by RAS manager interrupt dispatch paths.
- Called by RAS manager pre/post reset hooks.
- Rascore event notifications use `amdgpu_ras_process_begin()` and `amdgpu_ras_process_end()` through the system notifier table.
- SR-IOV VFs can forward poison events to virtualization-specific `ras_poison_handler` callbacks.

## Risks

- Reset synchronization depends on `amdgpu_ras_process_end()` completing the event; missing completion leads to timeout warnings.
- Sequence-number deduplication assumes FIFO behavior from rascore; stale handling bugs can associate events with wrong sequence numbers.
- Delayed work rescheduling during reset/recovery must avoid racing with final teardown.
- VF and PF event paths differ, so poison handling must be tested in both modes.

## Test/Build Signals

- Build signal: compiles against rascore process/UMC APIs and AMDGPU reset helpers.
- Runtime signal: UMC and poison-consumption interrupts produce queued rascore events, bad pages retire after reset, and pre-reset waits complete without timeout.
- Failure signal: repeated "Waiting for ras process" timeout warnings or unsaved bad pages indicate event completion/workqueue coordination issues.
