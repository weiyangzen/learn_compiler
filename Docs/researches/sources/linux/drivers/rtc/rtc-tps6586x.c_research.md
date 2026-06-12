# Research: sources/linux/drivers/rtc/rtc-tps6586x.c

## Purpose
This file implements the RTC driver for the TI TPS6586x PMIC. It exposes a 1 kHz tick-based counter as seconds, supports a limited-range alarm, and handles IRQ wake through the PMIC interrupt.

## Important APIs and Data Structures
`struct tps6586x_rtc` stores the child device, RTC device, IRQ, and software IRQ enable state. Register macros define control bits, counter/alarm registers, dummy read behavior, and the 14-bit alarm-valid range. `tps6586x_rtc_ops` provides time and alarm methods.

## Control Flow
Probe configures RTC control for 1 kHz tick mode, enables wakeup, allocates the RTC, sets range and alarm offset limit, requests a no-auto-enable threaded IRQ, registers the RTC, and disables RTC hardware on registration failure. Reading time performs a dummy read starting at `RTC_COUNT4_DUMMYREAD`, assembles five counter bytes into ticks, shifts by 10, and converts to `rtc_time`. Setting time disables RTC, writes five counter bytes from seconds shifted by 10, then re-enables RTC. Alarm setting toggles IRQ state, reads current time, rejects alarms more than `0x3fff` seconds out by programming a past time, writes a 3-byte alarm tick value, and returns. The IRQ handler reports `RTC_AF`.

## Dependencies
The driver depends on the TPS6586x MFD accessors, platform child device and IRQ, RTC core, PM sleep wake helpers, and platform alias `tps6586x-rtc`.

## Integration Points
It integrates with the PMIC parent through `tps6586x_reads()`, `tps6586x_writes()`, and bit update helpers. The RTC core uses `alarm_offset_max` and `start_secs`/`set_start_time` to model the hardware constraints.

## Risks
Alarm hardware only has a 14-bit seconds range, and the driver uses a past alarm value when the requested alarm is too far away. IRQ enabling is implemented by Linux IRQ enable/disable, not only PMIC mask bits. Time range is effectively 30-bit seconds. Failures during set-time after disabling RTC can leave it disabled.

## Test and Build Signals
Build with TPS6586x MFD support. Runtime checks should include tick-to-second conversion, set-time read-back, far-future alarm behavior, IRQ no-auto-enable behavior, wake IRQ suspend/resume, remove-time RTC disable, and `alarm_offset_max` reporting.
