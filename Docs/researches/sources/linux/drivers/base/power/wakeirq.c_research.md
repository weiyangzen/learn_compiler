# Research: sources/linux/drivers/base/power/wakeirq.c

## Purpose
This file manages the relationship between devices and IRQs that act as wakeup sources. It supports both reusing a device I/O IRQ as a wake IRQ and allocating a dedicated threaded wake IRQ, then synchronizes that IRQ’s enablement with runtime PM and suspend policy.

## Important APIs/data structures
The central structure is `struct wake_irq`, stored at `dev->power.wakeirq` and optionally linked into a `struct wakeup_source`.

Public APIs include `dev_pm_set_wake_irq()`, `devm_pm_set_wake_irq()`, `dev_pm_clear_wake_irq()`, `dev_pm_set_dedicated_wake_irq()`, `dev_pm_set_dedicated_wake_irq_reverse()`, `dev_pm_enable_wake_irq_check()`, `dev_pm_disable_wake_irq_check()`, `dev_pm_enable_wake_irq_complete()`, `dev_pm_arm_wake_irq()`, and `dev_pm_disarm_wake_irq()`.

## Control flow
Simple attachment uses `dev_pm_set_wake_irq()`, which allocates `wake_irq`, stores the device and IRQ number, and attaches it under `dev->power.lock`.

Dedicated IRQ setup flows through `__dev_pm_set_dedicated_wake_irq()`: it allocates metadata, names the IRQ, sets `IRQ_DISABLE_UNLAZY`, requests a threaded handler with `IRQF_NO_AUTOEN`, and marks status bits that runtime PM later interprets.

The dedicated threaded handler `handle_threaded_wake_irq()` either reports a wakeup event immediately when the IRQ is armed for wake, or calls `pm_runtime_resume()` to bring the device back up.

During runtime suspend/resume and force-suspend/resume, `runtime.c` calls the `*_wake_irq_*` helpers to lazily enable or disable the dedicated IRQ in the correct order, including the reverse-order variant that waits until after `runtime_suspend()`.

## Dependencies
This code depends on generic IRQ APIs, runtime PM APIs, wakeup event helpers from `wakeup.c`, and device-power bookkeeping in `struct device::power`.

## Integration points
`wakeup.c` attaches and detaches `wake_irq` objects from `struct wakeup_source`. `runtime.c` invokes the status-sensitive enable/disable helpers around PM callbacks. Drivers call the public setup helpers during probe and teardown. System suspend code uses `device_wakeup_arm_wake_irqs()` and `device_wakeup_disarm_wake_irqs()` indirectly through the wakeup framework.

## Risks
Ordering is the main hazard. A dedicated wake IRQ starts disabled, is lazily marked managed, may be reverse-enabled, and must not be spuriously left armed across state changes. Status-bit corruption would cause mismatched `enable_irq()` or `disable_irq_nosync()` calls. The threaded handler assumes the real interrupt service can be recovered by resuming the device rather than replaying lost I/O IRQ state.

## Test/build signals
Build signals are the exported setup and teardown symbols. Runtime validation should cover simple shared wake IRQs, dedicated wake IRQs, reverse-order dedicated wake IRQs, suspend-to-idle wake events, and runtime-resume-from-wake without a system sleep transition.
