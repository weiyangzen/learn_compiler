# Research: sources/linux/drivers/rtc/Kconfig

## Purpose
This file defines configuration options for the Linux RTC subsystem and the many hardware RTC drivers under `drivers/rtc`. It controls whether the RTC class exists, which userspace interfaces are built, time synchronization behavior, test coverage, NVMEM support, and individual chip drivers.

## Important APIs and data structures
As Kconfig source, the important elements are symbols rather than C APIs. Core symbols include `RTC_LIB`, `RTC_MC146818_LIB`, `RTC_CLASS`, `RTC_HCTOSYS`, `RTC_HCTOSYS_DEVICE`, `RTC_SYSTOHC`, `RTC_SYSTOHC_DEVICE`, `RTC_DEBUG`, `RTC_LIB_KUNIT_TEST`, `RTC_NVMEM`, `RTC_INTF_SYSFS`, `RTC_INTF_PROC`, `RTC_INTF_DEV`, `RTC_INTF_DEV_UIE_EMUL`, and `RTC_DRV_TEST`. Driver symbols are grouped by bus or platform, especially I2C RTC drivers in the shown section.

## Control flow
Kconfig evaluation starts with base library symbols, then `menuconfig RTC_CLASS`. When `RTC_CLASS` is enabled, the file exposes synchronization, debug, NVMEM, interface, test, and per-driver options. Driver entries use `depends on`, `select`, `default`, and help text to constrain valid builds and pull in required helper subsystems.

## Dependencies
Dependencies are expressed declaratively. Examples include `RTC_CLASS` depending on `!S390` and selecting `RTC_LIB`; interface symbols depending on `SYSFS` or `PROC_FS`; KUnit tests depending on `KUNIT`; and individual drivers depending on bus frameworks, MFD parents, OF, architecture symbols, `COMPILE_TEST`, or helper libraries such as regmap and watchdog.

## Integration points
This file feeds the build system through generated `CONFIG_RTC_*` symbols consumed by `drivers/rtc/Makefile` and C preprocessor guards in RTC core files. It also shapes userspace ABI availability by enabling sysfs, procfs, and character-device interfaces.

## Risks
Misconfigured dependencies can expose drivers without required parent frameworks or hide valid COMPILE_TEST coverage. Defaults such as `RTC_HCTOSYS=y`, `RTC_SYSTOHC=y`, and interface defaults tied to `RTC_CLASS` affect boot-time and runtime timekeeping behavior. The Kconfig file is long and ordered by driver category, so merge conflicts or misplaced entries can make options hard to find.

## Test and build signals
Signals include successful `olddefconfig` or menuconfig evaluation, expected `CONFIG_RTC_*` symbols in `.config`, successful builds of selected drivers from `Makefile`, and KUnit availability for `RTC_LIB_KUNIT_TEST`. Runtime behavior depends on selected interfaces and drivers, such as `/dev/rtcN`, `/sys/class/rtc`, and hctosys logs.
