# Research: sources/linux/arch/mips/dec/platform.c

## Purpose
- Registers the DEC RTC as a platform device using the machine-specific RTC base and slot size discovered during PROM identification.

## Important APIs and Data Structures
- `dec_rtc_resources[]` contains a single memory resource named `"rtc"`.
- `dec_rtc_info` sets `CMOS_RTC_FLAGS_NOFREQ` and a 64-bit address space.
- `dec_add_devices()` populates resource start/end from `RTC_PORT(0)` and `dec_kn_slot_size`, then registers `dec_rtc_device`.

## Control Flow
- Runs as a `device_initcall`, computing the RTC resource bounds at runtime before registering the device.

## Dependencies
- Depends on PROM/setup code having initialized `dec_kn_slot_size` and RTC port macros.

## Integration Points
- Publishes the platform RTC to the generic `rtc_cmos` driver.

## Risks
- A wrong slot-size calculation during machine identification would distort the RTC resource range.

## Test/Build Signals
- Signal is successful `rtc_cmos` platform registration on supported DEC machines.
