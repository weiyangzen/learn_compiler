# Research: sources/linux/include/uapi/linux/pmu.h

## Purpose
Exports the PowerMac PMU command, event, model, battery, and ioctl constants for legacy Apple Power Management Unit userspace.

## Important APIs/Data Structures
The header defines PMU command bytes (`PMU_SLEEP`, `PMU_READ_RTC`, `PMU_I2C_CMD`, and others), power and interrupt bit masks, I2C modes/statuses, anonymous enums for battery and PMU models, and ioctl commands such as `PMU_IOC_SLEEP`, `PMU_IOC_GET_BACKLIGHT`, and `PMU_IOC_SET_BACKLIGHT`.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 8 ioctl-style command encodings. Representative structs: none found in this header. Representative enums: none found in this header. Representative macros: `_UAPI_LINUX_PMU_H`, `PMU_DRIVER_VERSION`, `PMU_POWER_CTRL0`, `PMU_POWER_CTRL`, `PMU_ADB_CMD`, `PMU_ADB_POLL_OFF`, `PMU_WRITE_XPRAM`, `PMU_WRITE_NVRAM`, `PMU_READ_XPRAM`, `PMU_READ_NVRAM`, `PMU_SET_RTC`, `PMU_READ_RTC`, `PMU_SET_VOLBUTTON`, `PMU_BACKLIGHT_BRIGHT`, `PMU_GET_VOLBUTTON`, `PMU_PCEJECT`.

## Control Flow
Userspace sends ioctl requests to the PMU device or exchanges command bytes through PMU-specific interfaces; the kernel driver translates them to PMU transactions and returns model, sleep capability, backlight state, or ADB capability.

## Dependencies
Mostly standalone constants with `linux/ioctl.h` included for ioctl encoding. Direct includes: `linux/ioctl.h`. Include guard: `_UAPI_LINUX_PMU_H`. Representative ioctl commands: `PMU_IOC_SLEEP`, `PMU_IOC_GET_BACKLIGHT`, `PMU_IOC_SET_BACKLIGHT`, `PMU_IOC_GET_MODEL`, `PMU_IOC_HAS_ADB`, `PMU_IOC_CAN_SLEEP`, `PMU_IOC_GRAB_BACKLIGHT`.

## Integration Points
Used by PowerPC PMU drivers, legacy backlight/power utilities, and ADB-era platform management code.

## Risks
Many command values are hardware protocol bytes, so renumbering would affect real firmware. Ioctl argument types use `size_t`, which is sensitive to userspace word size compatibility.

## Test/Build Signals
Signals include UAPI compile tests on supported architectures, PMU driver build coverage, ioctl compatibility tests for 32-bit userspace where relevant, and platform smoke tests for backlight/sleep/model operations.
