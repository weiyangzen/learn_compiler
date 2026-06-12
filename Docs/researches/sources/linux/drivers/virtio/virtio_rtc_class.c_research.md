# Research: sources/linux/drivers/virtio/virtio_rtc_class.c

## Purpose
This file adapts a virtio RTC clock into the Linux RTC class interface. It lets a supported UTC-like virtio clock appear as an `rtc_device`, including time reads and optional alarm operations.

## Important APIs/data structures
`struct viortc_class` holds the backing `struct viortc_dev`, allocated `struct rtc_device`, virtio clock id, and a `stopped` flag protected by `rtc_lock()`. The RTC operation table `viortc_class_ops` provides `.read_time`, `.read_alarm`, `.set_alarm`, and `.alarm_irq_enable`. Public internal entry points are `viortc_class_init()`, `viortc_class_register()`, `viortc_class_stop()`, and `viortc_class_alarm()`.

## Control flow
RTC operations first call `viortc_class_get_locked()` to retrieve the wrapper through `viortc_class_from_dev()` and reject operations after stop with `-EBUSY`. `read_time` calls `viortc_read()` and converts nanoseconds to seconds and `struct rtc_time`. Alarm reads call `viortc_read_alarm()`, convert alarm nanoseconds to `rtc_wkalrm`, and expose the enabled flag. Alarm writes convert `rtc_time` to seconds, reject negative times and nanosecond overflow, then call `viortc_set_alarm()`. Alarm enable changes use `viortc_set_alarm_enabled()`.

`viortc_class_init()` allocates the wrapper and RTC device with device-managed allocation, configures unsupported RTC features, installs operations, and sets `range_max` from `U64_MAX / NSEC_PER_SEC`. Registration is delegated to `devm_rtc_register_device()`. Alarm notifications from the virtio alarm queue enter `viortc_class_alarm()`, validate the clock id, and call `rtc_update_irq()`.

## Dependencies
The file depends on `linux/rtc.h`, time conversion helpers, overflow checks, `uapi/linux/virtio_rtc.h`, and internal virtio RTC request wrappers declared in `virtio_rtc_internal.h`.

## Integration points
`virtio_rtc_driver.c` creates at most one RTC class clock through `viortc_class_init()` and `viortc_class_register()` when a UTC-smeared clock is present. The driver calls `viortc_class_alarm()` for alarm queue notifications and `viortc_class_stop()` during device removal.

## Risks
Only UTC-smeared clocks should be exposed through this class path, because RTC users do not expect leap-second steps. The stop gate prevents new operations during removal but relies on RTC locking discipline. Alarm notifications for a different clock id are dropped with a warning. Time precision is reduced to seconds for the RTC ABI.

## Test/build signals
Build with `CONFIG_VIRTIO_RTC_CLASS` enabled. Runtime signals include creation of an RTC device, successful `read_time`, alarm read/set/enable operations when `VIRTIO_RTC_F_ALARM` and per-clock alarm capability are present, and `RTC_AF | RTC_IRQF` delivery when the alarm queue reports the matching clock id.
