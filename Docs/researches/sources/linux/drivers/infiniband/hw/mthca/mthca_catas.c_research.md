# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_catas.c

## Purpose
This file monitors the firmware catastrophic-error buffer, dispatches fatal device events, logs diagnostic words, and optionally resets affected devices through an ordered workqueue.

## Important APIs/Data Structures
- `MTHCA_CATAS_POLL_INTERVAL` controls the 5-second polling cadence.
- `catas_list`, `catas_lock`, `catas_wq`, and `catas_work` coordinate devices needing reset.
- `catas_reset_disable` is a module parameter that suppresses automatic reset.
- `mthca_start_catas_poll()` maps the error buffer and starts the timer.
- `mthca_stop_catas_poll()` stops the timer, unmaps the buffer, and removes the device from the reset list.
- `mthca_catas_init()` / `mthca_catas_cleanup()` manage the global workqueue.

## Control Flow
The per-device timer scans mapped catastrophic-error words. A nonzero word calls `handle_catas()`, which marks the device inactive, emits `IB_EVENT_DEVICE_FATAL`, decodes and logs the error type and buffer contents, then queues reset work unless disabled. The workqueue serializes restart under `mthca_device_mutex` and calls `__mthca_restart_one()`.

## Dependencies
- Uses kernel timers, jiffies, workqueues, lists, spin locks, and ioremap.
- Depends on `mthca_dev.h` for device state and restart declarations.
- Uses PCI BAR information to map the firmware-reported catastrophic-error area.
- Dispatches RDMA core `ib_event` notifications.

## Integration Points
- Initialized at module load from `mthca_main.c` and cleaned up at module exit.
- Probe starts polling after firmware query populates catastrophic-error address/size; remove stops polling.
- Restart re-enters the PCI remove/probe flow in `mthca_main.c`.

## Risks
- Reset work invalidates the old `mthca_dev`; the code explicitly avoids using it after restart except through PCI drvdata.
- List removal during stop must coordinate with queued reset work.
- If the firmware-reported region cannot be mapped, catastrophic polling is disabled for that device.
- Automatic reset can be disabled, leaving the device fatal but not restarted.

## Test/Build Signals
- Build signal is linkage with `__mthca_restart_one()` and module init/exit.
- Runtime signals are fatal IB events, diagnostic error logs, optional reset success/failure logs, and no timer/list warnings during removal.
