# Research: sources/linux/include/linux/devm-helpers.h

## Purpose
This header provides small devres helpers for workqueue users. It lets drivers initialize delayed work or plain work and register an automatic cleanup action with the owning `struct device`, so outstanding work is canceled when the device is released or probe unwinds.

## Important APIs/Data Structures
The exported helpers are `devm_delayed_work_autocancel()` and `devm_work_autocancel()`. They wrap `INIT_DELAYED_WORK()` or `INIT_WORK()` and then call `devm_add_action()` with cleanup callbacks that invoke `cancel_delayed_work_sync()` or `cancel_work_sync()`.

## Control Flow
A driver passes a device, work object, and handler. Initialization happens first; if the devres action is registered successfully, later device-managed teardown calls the matching drop routine and synchronously cancels pending or running work.

## Dependencies
The header depends on `linux/device.h` for devres action registration and `linux/workqueue.h` for work item definitions and cancel helpers.

## Integration Points
It integrates with probe/remove paths that already use managed resources. It is useful for drivers that schedule worker callbacks from interrupts, timers, or async setup and need teardown ordering tied to the device lifetime.

## Risks
The work callback must not depend on resources that can be destroyed before the devres cleanup runs. Because cancellation is synchronous, callbacks that wait on teardown paths can deadlock if they take locks in the wrong order.

## Test/Build Signals
Build coverage should include drivers using both delayed and non-delayed helpers. Runtime signals are clean probe failure unwind, module unload, and device unbind with no use-after-free from late work execution.
