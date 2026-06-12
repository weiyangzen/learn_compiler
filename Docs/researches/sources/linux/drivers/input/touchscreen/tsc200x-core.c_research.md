# Research: sources/linux/drivers/input/touchscreen/tsc200x-core.c

## Purpose
This file provides the shared implementation for TI TSC2004 and TSC2005 touchscreen controllers. It owns register access policy, input registration, IRQ-driven sample processing, pressure calculation, pen-up detection, optional ESD recovery, sysfs self-test, and suspend/resume behavior.

## Important APIs/Data Structures
- `tsc200x_regmap_config` describes 8-bit register selectors, 16-bit values, stride, access flags, and writable ranges.
- `struct tsc200x_data` is the packed X/Y/Z1/Z2 bulk-read layout.
- `struct tsc200x` stores the regmap, input device, mutex/spinlock, pen-up timer, ESD delayed work, reset GPIO, plate resistance, and bus command callback.
- `tsc200x_irq_thread()` reads samples, validates coordinate and pressure data, filters stale readings, reports input events, and arms the pen-up timer.
- `tsc200x_probe()` is exported for bus wrappers and performs all common setup.

## Control Flow
Bus drivers call `tsc200x_probe()` with an IRQ, regmap, input id, and command callback. Probe configures input axes and pressure, reads properties, gets reset GPIO and `vio` regulator, resets/stops scanning, requests a threaded IRQ, registers input, and marks wakeup capability. Open starts scans and ESD work; close stops scans, disables IRQ, deletes timers, and cancels recovery. The IRQ path reports valid samples and the timer reports release after 40 ms without new data.

## Dependencies
The core depends on regmap, input and touchscreen helpers, threaded IRQs, timers, delayed work, GPIO reset, regulator enablement, generic device properties, and PM helpers. It depends on bus wrappers for command transport and regmap creation.

## Integration Points
It exports `tsc200x_probe`, `tsc200x_regmap_config`, `tsc200x_groups`, and `tsc200x_pm_ops` to `tsc2004.c` and `tsc2005.c`. Firmware properties include `ti,x-plate-ohms`, `ti,esd-recovery-timeout-ms`, optional `reset` GPIO, `vio` regulator, and `wakeup-source`.

## Risks
The ESD worker depends on both a reset GPIO and a meaningful timeout; without them recovery is disabled. Pressure computation rejects many invalid cases, so noisy Z1/Z2 data may produce dropped samples. The self-test temporarily disables scanning and requires reset GPIO visibility.

## Test/Build Signals
Compile both bus wrappers against the exported symbols. Runtime signals include successful input registration, valid IRQ sampling, pen-up timer behavior, `selftest` sysfs output when reset GPIO exists, and suspend/resume with wake IRQ enabled for wakeup-capable devices.
