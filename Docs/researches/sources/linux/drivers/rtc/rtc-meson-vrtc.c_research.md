# Research: sources/linux/drivers/rtc/rtc-meson-vrtc.c

## Purpose
This file implements the Amlogic Meson virtual wakeup RTC timer. It does not maintain independent battery-backed time; instead it reports system real time and programs a wakeup countdown on suspend.

## Important APIs and Data Structures
`struct meson_vrtc_data` stores the alarm MMIO register, cached absolute alarm time, and an enabled flag. `meson_vrtc_ops` exposes `read_time`, `set_alarm`, and `alarm_irq_enable`. `meson_vrtc_set_wakeup_time()` writes the relative wakeup countdown.

## Control Flow
Probe allocates state, maps the alarm register resource, enables wakeup, allocates/registers the RTC, and stores driver data. `read_time` returns `ktime_get_real_ts64()`. `set_alarm` caches an absolute alarm timestamp when enabled or clears it when disabled. Suspend converts the cached absolute alarm time into seconds from current real time and writes that countdown to hardware if it is still in the future. Resume clears the cached alarm time and writes zero to the wakeup register.

## Dependencies
The driver depends on platform MMIO resources, OF matching, RTC core, timekeeping APIs, and PM sleep callbacks.

## Integration Points
It binds to `amlogic,meson-vrtc`. Its alarm effect occurs during suspend, not through a normal IRQ callback. Wakeup behavior depends on the platform interpreting the mapped alarm register as a relative wake timer.

## Risks
The `enabled` field is set by `alarm_irq_enable()` but suspend only checks `alarm_time`, so disabled alarms with a cached time could still be considered depending on the sequence of RTC core calls. There is no `read_alarm`, no IRQ delivery, and no actual `set_time`. Alarms that are already in the past are logged but not reported as RTC events.

## Test and Build Signals
Build requires platform, OF, PM, and RTC support. Runtime validation should cover read_time mirroring system time, suspend programming a positive countdown, resume clearing hardware countdown, behavior when alarm time has passed, and core interactions between `set_alarm` and `alarm_irq_enable`.
