# Research: sources/linux/drivers/rtc/rtc-mt7622.c

## Purpose
This driver supports MediaTek SoC RTC blocks such as MT7622. It provides calendar time, full-date alarms, a hardware initialization sequence, and clock-managed platform integration.

## Important APIs/Data Structures
- `struct mtk_rtc` stores the RTC device, MMIO base, IRQ, and RTC clock.
- Register macros describe power-check, key/protection, control, time/alarm field, interrupt, and alarm-control registers.
- `MTK_RTC_TREG()` computes per-field time or alarm register offsets.
- `mtk_rtc_ops` provides read/set time and read/set alarm.

## Control Flow
Probe allocates state, maps MMIO, obtains and enables the `rtc` clock, gets the IRQ, requests the alarm interrupt, runs hardware init, enables wakeup, registers the RTC, and disables the clock on failure/remove. Hardware init writes magic values to power-check and protection registers, clears debounce, and starts the counter. Time reads repeatedly sample seconds until stable. Time setting validates the hardware-supported year range, stops the counter, writes fields, and restarts it. Alarm setting validates the alarm year, disables alarm control, synchronizes with any running IRQ handler, writes alarm fields, and enables all alarm match/interrupt bits.

## Dependencies
The driver depends on platform MMIO, a named `rtc` clock, one IRQ, OF compatibles `mediatek,mt7622-rtc` and `mediatek,soc-rtc`, and PM sleep wake IRQ support.

## Integration Points
The RTC core gets time and alarm operations, but no explicit `.alarm_irq_enable`; alarm enablement is tied to `set_alarm()`. Suspend/resume enables IRQ wake if the device is wake-capable.

## Risks
The valid year window deliberately excludes `tm_year == 100` and only supports 2001-2099. `set_alarm()` ignores `wkalrm->enabled` and always writes `RTC_AL_ALL`, so disabled alarm semantics depend on upper-layer behavior or prior control state. The init sequence writes magic values with no readback verification.

## Test/Build Signals
Build with platform, clock, RTC, and PM support. Runtime tests should cover clock absence, year validation boundaries, time consistency across second rollover, alarm delivery and acknowledgement, suspend wake, and clock disable on remove or probe failure.
