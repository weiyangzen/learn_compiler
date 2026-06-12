# Research: sources/linux/drivers/gpu/drm/imagination/pvr_power.c

## Purpose

This file implements PowerVR device power sequencing, runtime PM callbacks, firmware start/stop coordination, watchdog monitoring, GPU reset, and device-lost handling. It bridges platform power operations, firmware power commands, IRQ state, queues, and DRM unplug behavior.

## Important APIs/Data Structures

- Public entry points include `pvr_device_lost()`, `pvr_power_is_idle()`, `pvr_watchdog_init()`, `pvr_watchdog_fini()`, `pvr_power_device_suspend()`, `pvr_power_device_resume()`, `pvr_power_device_idle()`, and `pvr_power_reset()`.
- `pvr_power_sequence_ops_manual` powers the GPU with clocks and an optional reset line. `pvr_power_sequence_ops_pwrseq` delegates power on/off to a Linux power sequencer.
- Firmware power transitions use `struct rogue_fwif_kccb_cmd` with `ROGUE_FWIF_KCCB_CMD_POW`, `ROGUE_FWIF_POW_FORCED_IDLE_REQ`, and `ROGUE_FWIF_POW_OFF_REQ`.
- Watchdog state is stored in `pvr_dev->watchdog`, including delayed work, previous KCCB command progress, and consecutive stall count.
- Reset coordination uses `pvr_dev->reset_sem`, IRQ disable/enable, queue pre/post reset hooks, firmware stop/start helpers, runtime PM references, and the `pvr_dev->lost` flag.

## Control Flow

- `pvr_power_device_resume()` enters the DRM device, runs the platform `power_on()` sequence, and if firmware had already booted, re-enables IRQs, starts firmware, waits for boot, and schedules the watchdog.
- `pvr_power_device_suspend()` enters the DRM device, asks firmware to idle and power off when booted, disables IRQs for runtime suspend, stops firmware, and powers off the platform.
- `pvr_power_is_idle()` treats the GPU as idle only when firmware reports `ROGUE_FWIF_POW_IDLE` and the KCCB has no pending command work.
- The watchdog runs every 500 ms while the device is not lost. It takes a runtime PM reference only if the device is already active, verifies firmware boot state, checks KCCB progress, sends health checks when useful, and hard-resets on detected stalls.
- `pvr_power_reset()` takes a runtime PM reference, locks reset state, disables IRQs, optionally stops queues for hard reset, disables firmware, performs soft or hard reset work, clears firmware IRQ state, restarts firmware, restarts queues, and restores IRQ/runtime PM state.
- `pvr_device_lost()` sets the lost flag and calls `drm_dev_unplug()` so userspace sees the DRM device as removed after unrecoverable GPU failure.

## Dependencies

- Internal dependencies include `pvr_device.h`, `pvr_fw.h`, `pvr_fw_startstop.h`, `pvr_power.h`, `pvr_queue.h`, and `pvr_rogue_fwif.h`.
- DRM helpers provide device enter/exit, managed resources, and logging. Runtime PM provides active/suspended state management and idle callbacks.
- Kernel facilities include clocks, reset controls, IRQ disable/enable APIs, platform devices, OF/power domains, power sequencer consumers, delayed work, timers, mutexes, and polling helpers.
- Queue integration relies on `pvr_queue_device_pre_reset()` and `pvr_queue_device_post_reset()` to stop and restart schedulers across hard reset.

## Integration Points

- Platform probe selects either manual clock/reset sequencing or pwrseq-based sequencing through `pvr_device_data->pwr_ops`.
- Firmware command paths use `pvr_kccb_send_cmd_powered()` and `pvr_wait_for_fw_boot()` to synchronize power-state transitions with firmware.
- Runtime PM calls `pvr_power_device_suspend()`, `pvr_power_device_resume()`, and `pvr_power_device_idle()` through the driver's PM operations.
- MMU flushing and watchdog recovery call `pvr_power_reset()` when firmware stops responding.
- Queue scheduling integrates with reset so active and idle queue schedulers are stopped before hard reset and restarted afterward.

## Risks

- `pvr_power_get_clear()` logs and retries runtime PM errors, but `pvr_power_reset()` only warns on failure and continues, so reset can proceed without a confirmed PM reference.
- IRQ state is delicate: hard reset uses `disable_irq()`, soft reset uses `disable_irq_nosync()`, runtime suspend disables IRQs, and device-lost paths intentionally leave IRQs disabled.
- Watchdog `pvr_watchdog_kccb_stalled()` stores `list_empty(&pvr_dev->queues.active)` in a variable named `has_active_contexts`; the naming is inverted and can confuse maintenance of health-check behavior.
- Firmware disable for non-hard reset depends on firmware responding to idle and power-off commands; failure escalates to hard reset, and hard reset failure permanently marks the device lost.
- Power sequencing rollback must keep clocks, resets, firmware boot flags, and runtime PM state consistent across partially failed suspend/resume/reset paths.

## Test/Build Signals

- Build signal: both `pvr_power_sequence_ops_manual` and `pvr_power_sequence_ops_pwrseq` should link, including platform configurations with or without optional reset control.
- Runtime PM signal: repeated suspend/resume cycles should power clocks or pwrseq off/on, preserve firmware boot state, and keep IRQ balancing correct.
- Watchdog signal: with active firmware, KCCB progress should reset stall counters; injected KCCB stalls should trigger a hard reset and either recovery or device-lost unplug.
- Reset tests should cover soft reset success, soft reset escalation to hard reset, hard reset firmware restart, queue stop/start behavior, and failure paths that leave the device marked lost.
