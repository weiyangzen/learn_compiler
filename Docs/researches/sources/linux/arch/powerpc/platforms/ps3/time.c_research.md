# Research: sources/linux/arch/powerpc/platforms/ps3/time.c

## Purpose
This file provides PS3-specific timebase calibration, boot-time wall-clock retrieval, and RTC device registration.

## Important APIs/data structures
`ps3_calibrate_decr()` reads the BE timebase frequency from the PS3 repository and sets `ppc_tb_freq` plus a derived `ppc_proc_freq`. `read_rtc()` wraps `lv1_get_rtc()`. `ps3_get_boot_time()` combines the hypervisor RTC with the OS-area offset. `ps3_rtc_init()` registers a simple `rtc-ps3` platform device when PS3 LV1 firmware is present.

## Control flow
During machine registration, the PS3 machine descriptor points `.calibrate_decr` and `.get_boot_time` at this file. Calibration reads the first BE's timebase frequency and crashes with `BUG_ON()` if unavailable. Boot-time queries read the LV1 RTC and apply `ps3_os_area_get_rtc_diff()` so Linux sees the adjusted timestamp. A `device_initcall` later exposes an RTC platform device for the RTC driver stack.

## Dependencies
This code depends on PS3 firmware detection, LV1 RTC services, the PS3 repository metadata layer, and PS3 OS-area support from `platform.h`.

## Integration points
It feeds the generic powerpc timekeeping core through the PS3 machine descriptor and connects to the Linux RTC subsystem through `platform_device_register_simple("rtc-ps3", ...)`.

## Risks
Both calibration and RTC reads use `BUG_ON()` on LV1 failure, so a firmware issue can crash early boot. `ppc_proc_freq` is derived by multiplying the timebase by 40, which is a platform assumption rather than a queried property. The RTC device is only registered if the firmware feature bit is present, so feature detection must stay accurate.

## Test/build signals
The key hooks are `device_initcall(ps3_rtc_init)` and the PS3 machine descriptor in `setup.c`. Successful boot should show correct timebase frequency, valid boot timestamps, and an `rtc-ps3` platform device. Failure symptoms would be early boot BUGs or missing RTC registration on PS3.
