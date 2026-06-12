# Research: sources/linux/drivers/iio/trigger/iio-trig-loop.c

## Purpose
This file implements an experimental IIO software trigger type named `loop` that polls as fast as a kernel thread can run.

## Important APIs/Data Structures
- `struct iio_loop_info` embeds an IIO software trigger and stores the active kthread.
- `iio_loop_thread()` repeatedly calls `iio_trigger_poll_nested()` until stopped, while participating in freezer handling.
- `iio_loop_trigger_set_state()` starts or stops the kthread.
- `iio_trig_loop_probe()` and remove implement the software-trigger lifecycle.

## Control Flow
Creating a loop trigger allocates state and an IIO trigger, installs trigger ops, registers it, and exposes it as an IIO software trigger type. Enabling starts a named kthread that continuously polls the trigger; disabling stops that thread. Removal unregisters and frees the trigger and state.

## Dependencies
The implementation depends on kthreads, freezer APIs, IIO trigger core, and IIO software trigger support. It is selected by `CONFIG_IIO_TIGHTLOOP_TRIGGER`.

## Integration Points
The trigger is created through the IIO software trigger/configfs path and can be selected by compatible IIO buffered devices. It is intended for lower-half-only trigger consumers because it does not emulate hardware interrupt top halves.

## Risks
The loop can consume substantial CPU and may starve low-power systems. Disable assumes a valid thread exists after enable; unexpected state transitions need framework discipline. The source comments call the design experimental and warn about devices requiring top-half behavior.

## Test/Build Signals
Build with `IIO_SW_TRIGGER`. Runtime tests should create the trigger, attach a simple buffered device, confirm high-rate sampling, disable it cleanly, and verify freezer/suspend behavior under load.
