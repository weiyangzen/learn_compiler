# Research: sources/linux/drivers/accel/qaic/qaic_timesync.h

## Purpose
Declares the QAIC timesync subsystem API used by the main driver for registration and suspend-time timer shutdown.

## Important APIs/Data Structures
Exports `qaic_timesync_init()`, `qaic_timesync_deinit()`, and `qaic_mqts_ch_stop_timer(struct mhi_device *mhi_dev)`. It includes `<linux/mhi.h>` because the stop helper takes an `mhi_device`.

## Control Flow
This header has no runtime behavior. It only exposes function signatures.

## Dependencies
Depends on the MHI type definition and on `qaic_timesync.c` providing the exported functions.

## Integration Points
Included by `qaic_drv.c`, which starts the timesync drivers at module init, stops the periodic timer on suspend, and unregisters both channels at module exit.

## Risks
Low risk; mismatched declarations would surface as compile or link failures.

## Test/Build Signals
Compilation and successful module init/exit are the relevant signals. Suspend-time behavior exercises `qaic_mqts_ch_stop_timer()`.
