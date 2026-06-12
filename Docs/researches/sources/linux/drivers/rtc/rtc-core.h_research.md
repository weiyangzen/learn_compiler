# Research: sources/linux/drivers/rtc/rtc-core.h

## Purpose
`rtc-core.h` is a private RTC subsystem header that gates optional RTC device, procfs, and sysfs integration behind Kconfig selections. It lets core code call interface setup/teardown helpers without scattering preprocessor checks.

## Important APIs/Data Structures
The header declares or stubs `rtc_dev_init()`, `rtc_dev_prepare()`, `rtc_proc_add_device()`, `rtc_proc_del_device()`, and `rtc_get_dev_attribute_groups()`. It does not define private structs; it assumes `struct rtc_device` and `struct attribute_group` are visible to including core files.

## Control Flow
There is no independent runtime flow. When `CONFIG_RTC_INTF_DEV` is enabled, device-node initialization and preparation functions are linked from the RTC dev interface; otherwise inline no-op stubs are used. The same pattern applies to procfs add/delete helpers and sysfs attribute group retrieval.

## Dependencies
The header depends on RTC core compilation context and Kconfig symbols `CONFIG_RTC_INTF_DEV`, `CONFIG_RTC_INTF_PROC`, and `CONFIG_RTC_INTF_SYSFS`.

## Integration Points
RTC core files include this header to register optional userspace interfaces for each `rtc_device`. It is an internal contract between the RTC class core and the optional `dev.c`, proc, and sysfs support code.

## Risks
Because this header provides no-op fallbacks, missing Kconfig support can look like successful compilation while expected userspace files are absent at runtime. Signature drift between declarations here and implementations in RTC interface files would break builds.

## Test/Build Signals
Build should be tested with each optional interface enabled and disabled. Runtime signals are the presence or absence of `/dev/rtc*`, proc entries, and sysfs attribute groups according to the selected Kconfig options.
