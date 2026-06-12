# Research: sources/linux/include/linux/pm_wakeup.h

## Purpose
Defines wakeup-source tracking and device wakeup policy helpers used by suspend, autosleep, and wake IRQ handling.

## Important APIs/data structures
`struct wakeup_source` records name, id, list entry, lock, optional `wake_irq`, timer, time accounting, event counters, associated device, and active/autosleep flags. APIs include wakeup source register/unregister and iteration, `device_wakeup_enable/disable()`, capability setters, `pm_stay_awake()`, `pm_relax()`, timed wakeup events, hard wakeup events, `device_init_wakeup()`, and `devm_device_init_wakeup()`.

## Control flow
Drivers mark devices wake-capable, enable wakeup policy, then signal wakeup activity around events. During system sleep, the PM core consults device wakeup state and wakeup-source counters to decide whether suspend should abort.

## Dependencies
The header requires inclusion through `device.h`, uses list, spinlock, timer, ktime, devres, and device power fields.

## Integration points
Wake IRQs, device PM, sysfs wakeup attributes, autosleep accounting, and suspend abort logic consume this interface.

## Risks
`CONFIG_PM_SLEEP` changes semantics: fallback code stores `should_wakeup` but does not register real wakeup sources or track timers. `device_init_wakeup(false)` disables wakeup before clearing capability.

## Test/build signals
Build both sleep and non-sleep PM configs. Tests should check event counters, timed relax behavior, wake path flags, out-of-band wakeup flags, and devm cleanup.
