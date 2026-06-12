# Research: sources/linux/arch/mips/cobalt/rtc.c

## Purpose
- Registers the MC146818-compatible RTC as a platform device with both I/O-port and IRQ resources.

## Important APIs and Data Structures
- `cobalt_rtc_resource[]` contains the `0x70-0x77` I/O range and `RTC_IRQ`.
- `cobalt_rtc_add()` allocates a `"rtc_cmos"` platform device and attaches both resources.

## Control Flow
- During `device_initcall`, the code allocates, populates, and registers the RTC device, unwinding on failure.

## Dependencies
- Depends on the generic CMOS RTC driver and on `RTC_IRQ` definitions matching the board wiring.

## Integration Points
- Publishes board RTC hardware to the common `rtc_cmos` driver.

## Risks
- The code assumes PC-style RTC resource wiring; variations would need a different resource description.

## Test/Build Signals
- Success is indicated by `rtc_cmos` probe and functioning RTC interrupts/timekeeping.
