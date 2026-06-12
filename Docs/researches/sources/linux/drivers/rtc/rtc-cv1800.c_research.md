# Research: sources/linux/drivers/rtc/rtc-cv1800.c

## Purpose
`rtc-cv1800.c` implements the Sophgo CV1800 RTC as a platform child of a syscon/regmap parent. It provides second-counter timekeeping, alarm programming, interrupt delivery, and backup-domain timestamp mirroring.

## Important APIs/Data Structures
`struct cv1800_rtc_priv` holds the RTC device, parent regmap, clock, and IRQ. Register definitions cover second pulse selection, alarm time/enable, set-counter trigger, current counter value, and backup-domain macro registers. `cv1800_rtc_ops` provides time, alarm, and alarm IRQ enable methods.

## Control Flow
Probe obtains the parent regmap from the parent OF node, gets the IRQ, enables the parent's `rtc` clock, marks the device wake-capable, allocates an RTC with `range_max = U32_MAX`, requests a high-triggered alarm IRQ, and registers the RTC. Reads reject disabled RTC state, then convert `SEC_CNTR_VAL` to `rtc_time`. Set-time writes the target seconds to `SET_SEC_CNTR_VAL`, triggers the update, mirrors seconds to `MACRO_RG_SET_T`, and selects the internal second pulse. Alarm set disables the alarm, writes absolute seconds to `ALARM_TIME`, and restores requested enable state. The IRQ handler reports `RTC_AF` and disables the alarm.

## Dependencies
The driver depends on platform devices, parent syscon/regmap access, clocks, IRQs, OF, and RTC core.

## Integration Points
It registers platform id `cv1800b-rtc` under driver name `sophgo-cv1800-rtc`. The parent device must expose a regmap and `rtc` clock. Userspace uses the RTC class, and the interrupt path provides alarm notification.

## Risks
Most regmap operations ignore return codes after probe, so bus/register failures can produce silent RTC errors. `cv1800_rtc_enabled()` depends on `SEC_PULSE_GEN` bit polarity; wrong interpretation makes time unreadable. The interrupt handler unconditionally disables the alarm, enforcing oneshot behavior. Seconds are stored in 32-bit registers, limiting range.

## Test/Build Signals
Build should cover syscon/regmap, clock, platform, IRQ, and RTC APIs. Runtime signals include successful parent regmap lookup, clock enable, read failure before enable if applicable, set/read round trips, alarm IRQ delivery followed by disabled alarm state, and correct wakeup capability exposure.
