# Research: sources/linux/drivers/rtc/interface.c

## Purpose
`interface.c` is the RTC subsystem's central exported API layer. It validates and offsets times, serializes calls into device `rtc_class_ops`, manages class-level alarm timers, emulates legacy update/periodic interrupts, forwards RTC IRQ wakeups into workqueue processing, and exposes helpers for clock offset adjustment.

## Important APIs And Data Structures
- `struct rtc_device`: carries `ops`, `ops_lock`, feature bits, hardware range metadata, wake state, legacy IRQ queues, `timerqueue`, `aie_timer`, `uie_rtctimer`, and PIE hrtimer state.
- `struct rtc_class_ops`: low-level driver callbacks for `read_time`, `set_time`, alarms, IRQ enable, and offset correction.
- Exported APIs include `rtc_read_time()`, `rtc_set_time()`, `rtc_read_alarm()`, `rtc_set_alarm()`, `rtc_update_irq_enable()`, `rtc_alarm_irq_enable()`, `rtc_update_irq()`, `rtc_timer_start()`, `rtc_timer_cancel()`, `rtc_read_offset()`, and `rtc_set_offset()`.
- `struct rtc_timer` plus the device `timerqueue` implement framework-managed alarm and update timers.
- Tracepoints from `trace/events/rtc.h` record reads, writes, alarm programming, IRQ frequency, and timerqueue actions.

## Control Flow
Time reads lock `ops_lock`, call the driver's `read_time`, apply expanded-range offsets with `rtc_add_offset()`, then validate with `rtc_valid_tm()`. Time writes validate calendar fields and device range, subtract any hardware offset when needed, temporarily disable update interrupts, call the driver's `set_time`, and schedule `irqwork` because timers may have crossed their deadlines.

Alarm reads use the framework's `aie_timer` state in the public `rtc_read_alarm()` path, while `__rtc_read_alarm()` can repair incomplete hardware alarm fields by bracketing the hardware read with current-time reads and rolling the alarm into the next day/month/year. Alarm writes validate the future deadline, store it into `aie_timer`, and enqueue it only when enabled.

`rtc_timer_enqueue()` adds timers to the timerqueue and reprograms the earliest hardware alarm through `__rtc_set_alarm()`. `rtc_timer_do_work()` drains expired timers, fires callbacks, requeues periodic timers, and programs the next alarm or disables the hardware alarm when no timers remain. Legacy AIE/UIE/PIE events wake waiters, fasync users, and optional hrtimer-based periodic IRQ emulation.

## Dependencies
- RTC core types and calendar helpers from `<linux/rtc.h>` and `lib.c`.
- Kernel locking, hrtimer, workqueue, PM wakeup, module, fasync, and timerqueue infrastructure.
- Optional `CONFIG_RTC_INTF_DEV_UIE_EMUL` path for update interrupt emulation.
- Low-level drivers supply `rtc_class_ops` and feature bits such as `RTC_FEATURE_ALARM`, `RTC_FEATURE_UPDATE_INTERRUPT`, and `RTC_FEATURE_ALARM_RES_MINUTE`.

## Integration Points
- RTC character device, sysfs, proc, and in-kernel users call these exported APIs instead of direct driver callbacks.
- Driver IRQ handlers call `rtc_update_irq()` to schedule framework alarm processing.
- Device registration initializes class timers and may call `rtc_initialize_alarm()`.
- `proc.c` and many chip drivers rely on this layer to normalize alarm ranges, one-shot semantics, wake behavior, and trace visibility.

## Risks
- `ops_lock` protects both driver callbacks and timerqueue state; lock ordering or missed locking can race alarm reprogramming with IRQ work.
- Offset and range handling is subtle for hardware with limited year ranges; wrong `range_min`, `range_max`, or `start_secs` can expose shifted times incorrectly.
- Near-future alarms can expire in the race between current-time validation and hardware programming; this code deliberately returns `-ETIME` for that edge.
- UIE and AIE share alarm hardware on many devices, so enabling/disabling one path can disrupt the other if feature bits are inaccurate.

## Test/Build Signals
- Build coverage should include `CONFIG_RTC_INTF_DEV_UIE_EMUL` enabled and disabled.
- Runtime signals include RTC tracepoints, `dev_dbg()` invalid-time logs, and `dev_err()` from failed alarm reprogramming.
- Useful tests are read/set time around range boundaries, incomplete alarm field normalization, one-second alarm races, periodic timers, UIE emulation, and offset read/write callbacks.
