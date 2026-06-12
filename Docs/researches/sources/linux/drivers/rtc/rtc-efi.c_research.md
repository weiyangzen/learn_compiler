# Research: sources/linux/drivers/rtc/rtc-efi.c

## Purpose
This file implements a platform RTC class driver that exposes EFI runtime `get_time` and `set_time` services through the Linux RTC subsystem.

## Important APIs and Data Structures
- `efi_read_time()` calls `efi.get_time()` and converts `efi_time_t` into `struct rtc_time`.
- `efi_set_time()` converts RTC time to `efi_time_t` and calls `efi.set_time()`.
- `efi_procfs()` prints EFI time and capability data in the RTC proc output.
- `efi_rtc_ops` contains read, set, and proc callbacks.

## Control Flow
Probe first calls `efi.get_time()` to confirm runtime RTC access is usable. It allocates an RTC device, stores it as platform data, assigns EFI ops, clears alarm support, marks the platform device wake-capable, and registers the RTC. Read validates each EFI field before filling `rtc_time`, computes yday/wday locally, and maps EFI daylight flags. Set writes an unspecified timezone and zero nanoseconds.

## Dependencies
The driver depends on EFI runtime services, platform device registration, RTC core, and time conversion helpers. It has no hardware register access, IRQ, alarm, or nvmem integration.

## Integration Points
It binds to platform device `rtc-efi`. User space gets a basic RTC backed by firmware runtime services. `/proc/driver/rtc` includes EFI capability fields such as resolution, accuracy, and sets-to-zero.

## Risks
EFI runtime service failures map to broad `-EINVAL`/`-EIO` errors. `compute_wday()` assumes a proleptic calendar convention that works for the targeted RTC range but is manually implemented. Alarm support is explicitly disabled. Firmware timezone/daylight behavior may not match OS policy, and set-time always writes `EFI_UNSPECIFIED_TIMEZONE`.

## Test/Build Signals
Build on EFI-enabled platforms with `rtc-efi` support. Runtime validation should confirm probe succeeds only when `efi.get_time()` returns `EFI_SUCCESS`, reads reject malformed firmware values, set-time returns success only on EFI success, and RTC features do not advertise alarms.
