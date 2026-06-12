# Research: sources/linux/drivers/rtc/rtc-ps3.c

## Purpose
This file implements the PlayStation 3 RTC platform driver. It exposes the hypervisor RTC as a Linux RTC device while storing user-set adjustments as an OS-area offset rather than writing the hardware counter.

## Important APIs/data structures
The driver has no private structure. `read_rtc()` wraps `lv1_get_rtc()` and returns the hypervisor value. `ps3_rtc_ops` supplies `.read_time` and `.set_time` only.

## Control flow
Probe allocates an RTC device, installs the PS3 ops, sets a very large range, stores the RTC as platform driver data, and registers it. Reads call `read_rtc()`, add `ps3_os_area_get_rtc_diff()`, and convert to `rtc_time`. Sets compute the difference between requested Unix time and the current hypervisor RTC value, then store it through `ps3_os_area_set_rtc_diff()`.

## Dependencies
The driver depends on the platform bus, RTC core, PS3 architecture helpers, and LV1 hypervisor calls. `read_rtc()` uses `BUG_ON(result)`, so hypervisor failures are treated as fatal.

## Integration points
The platform alias is `rtc-ps3`, and registration uses `module_platform_driver_probe()`. The OS area stores the persistent RTC difference used by reads and writes. The RTC core sees a simple time-only device with no alarm or IRQ support.

## Risks
Any failure from `lv1_get_rtc()` triggers `BUG_ON`, which is severe but reflects the platform assumption that the hypervisor call must work. Setting time never changes hardware, only the offset, so other firmware or OS components must agree on the offset convention. There is no alarm, wake, or voltage-loss reporting.

## Test/build signals
Build coverage is architecture/platform dependent on PS3 support. Runtime signals include successful platform probe, valid LV1 RTC reads, offset persistence through PS3 OS area helpers, and RTC core read/set round trips.
