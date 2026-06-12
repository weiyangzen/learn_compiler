# Research: sources/linux/include/linux/rtc.h

## Purpose
This header defines the kernel RTC class interface, time conversion helpers, device state, timer support, IRQ/update APIs, registration helpers, NVMEM integration, and sysfs group hooks.

## Important APIs/Data Structures
Important structures are `struct rtc_class_ops`, `struct rtc_timer`, and `struct rtc_device`. Public APIs include `rtc_month_days()`, `rtc_year_days()`, `rtc_valid_tm()`, `rtc_tm_to_time64()`, `rtc_time64_to_tm()`, `rtc_tm_to_ktime()`, `rtc_ktime_to_tm()`, `rtc_read_time()`, `rtc_set_time()`, `rtc_read_alarm()`, `rtc_set_alarm()`, `rtc_update_irq()`, `rtc_timer_start()`, `rtc_timer_cancel()`, `rtc_irq_set_state()`, `rtc_alarm_irq_enable()`, `rtc_read_offset()`, `rtc_set_offset()`, and devm registration helpers.

## Control Flow
Hardware drivers populate `rtc_class_ops` and register an `rtc_device`. Core RTC functions lock `ops_lock`, call driver operations, maintain char-device/interrupt state, and dispatch alarm/update/periodic events through timerqueue, hrtimer, workqueue, and wait queues. Time conversion helpers translate between `struct rtc_time`, `time64_t`, and `ktime_t`.

## Dependencies
The header depends on kernel device/class infrastructure, `uapi/linux/rtc.h`, interrupt handling, cdev, poll, mutexes, timerqueue, workqueue, hrtimer, seq files, NVMEM provider support, and optional sysfs/NVMEM configs.

## Integration Points
RTC hardware drivers include this header for class registration and operation callbacks. User-facing integration occurs through `/dev/rtc*`, sysfs, proc hooks, alarm IRQs, and optional NVMEM cells. `rtc_hctosys_ret` connects to boot-time hardware-clock-to-system-clock behavior.

## Risks
Driver callbacks are usually called under `ops_lock`; violating locking assumptions can race with time/alarm updates. `set_offset_nsec`, range limits, and alarm offset bounding affect correctness for slow buses and limited hardware. The local snapshot contains a duplicated condition line in `rtc_bound_alarmtime()`, a likely build or review issue to verify.

## Test/Build Signals
Build with RTC class, dev, sysfs, NVMEM, and UIE emulation options. Runtime tests should include time read/set, alarm set/read/enable, periodic/update IRQ emulation, range bounding, offset adjustment, and devm registration cleanup.
