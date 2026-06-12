# Research: sources/linux/drivers/rtc/dev.c

## Purpose
This file implements the `/dev/rtcN` character-device interface for RTC devices. It handles open exclusivity, interrupt reads and polling, legacy and modern RTC ioctls, optional update-interrupt emulation, fasync notification setup, and cdev preparation.

## Important APIs and data structures
The file defines `rtc_dev_prepare()` and `rtc_dev_init()` for use by the RTC class core. File operations include `rtc_dev_open()`, `rtc_dev_read()`, `rtc_dev_poll()`, `rtc_dev_ioctl()`, optional compat ioctl, fasync, and release. It operates on `struct rtc_device`, `struct rtc_time`, `struct rtc_wkalrm`, `struct rtc_param`, wait queues, IRQ state, and optional UIE emulation work/timer fields.

## Control flow
`rtc_dev_init()` allocates a major region for up to 16 RTC devices. `rtc_dev_prepare()` assigns `devt`, initializes optional UIE emulation, and initializes the device cdev. Open enforces single-open with `RTC_DEV_BUSY` and clears IRQ data. Reads wait for `rtc->irq_data` unless nonblocking or interrupted, then return interrupt flags/count to userspace. Poll reports readable state when IRQ data is present. Ioctl validates permissions, dispatches time, alarm, periodic interrupt, update interrupt, parameter, and driver-specific commands. Release disables update and periodic IRQs and clears the busy bit.

## Dependencies
The implementation depends on `CONFIG_RTC_INTF_DEV` inclusion through the Makefile, the RTC core interface functions from `rtc-core.h`, Linux cdev and file APIs, wait queues, timers/workqueues for UIE emulation, capability checks, uaccess, and compat support.

## Integration points
`class.c` calls `rtc_dev_init()` at RTC subsystem init and `rtc_dev_prepare()` during device registration. Hardware drivers provide `rtc_class_ops` used indirectly by ioctl helpers such as `rtc_read_time()`, `rtc_set_time()`, `rtc_read_alarm()`, `rtc_set_alarm()`, `rtc_irq_set_state()`, and parameter callbacks.

## Risks
Only 16 RTC character devices are supported by `RTC_DEV_MAX`. Reads consume and clear `irq_data`, so multiple readers are not supported and open is exclusive. Several ioctls temporarily drop `ops_lock` around operations that may sleep, so device removal relies on class-level teardown setting `ops` safely. UIE emulation polls hardware time and can be expensive, which matches the Kconfig warning.

## Test and build signals
Build requires `CONFIG_RTC_INTF_DEV`; UIE emulation requires `CONFIG_RTC_INTF_DEV_UIE_EMUL`. Runtime signals include `/dev/rtcN`, exclusive-open `-EBUSY`, successful `RTC_RD_TIME` and alarm ioctls, permission enforcement for time-setting and high-frequency periodic IRQs, readable poll events on RTC interrupts, and clean shutdown of periodic/update IRQs on close.
