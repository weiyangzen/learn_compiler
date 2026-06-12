# Research: sources/linux/arch/mips/loongson2ef/common/rtc.c

## Purpose
- Registers the MC146818-compatible RTC as a platform device for Loongson systems using legacy CMOS RTC resources.

## Important APIs/Data Structures
- `loongson_rtc_resources[]` provides an I/O resource covering `RTC_PORT(0..1)` and an IRQ resource at `RTC_IRQ`.
- `loongson_rtc_device` names the device `rtc_cmos` for the generic RTC CMOS driver.

## Control Flow
- A `device_initcall` registers the platform device and otherwise contains no dynamic logic.

## Dependencies
- Depends on the platform bus and generic `rtc_cmos` driver behavior; resource constants come from `mc146818rtc.h`.

## Integration Points
- Complements `common/time.c`, which reads persistent time from the same RTC hardware.

## Risks
- Hard-coded legacy ports and IRQ only work if board firmware/hardware matches PC-style RTC wiring.

## Test/Build Signals
- The build signal is device registration; runtime evidence is that `/dev/rtc` appears and the system clock can be read from CMOS.
