# Research: sources/linux/drivers/rtc/rtc-amlogic-a4.c

## Purpose
`rtc-amlogic-a4.c` supports Amlogic A4/A5 RTC controllers. It manages seconds-counter timekeeping, one alarm, optional gray-code storage, oscillator selection between 32 kHz and 24 MHz-derived clocks, and second adjustment through insert/swallow correction.

## Important APIs And Data Structures
- `struct aml_rtc_config` marks SoCs that store counter/alarm values in gray code.
- `struct aml_rtc_data` stores regmap, RTC device, IRQ, oscillator/sys clocks, enabled state, and config.
- `aml_rtc_ops` implements time, alarm, alarm enable, and offset read/set.
- Register groups include `RTC_CTRL`, `RTC_COUNTER_REG`, `RTC_ALARM0_REG`, `RTC_SEC_ADJUST_REG`, interrupt mask/clear/status, and oscillator controls.

## Control Flow
Probe maps MMIO through regmap, obtains the alarm IRQ, gets the `osc` clock and enabled `sys` clock, verifies oscillator rate, initializes oscillator/control state, enables wake capability, requests the IRQ, sets range to 32-bit seconds, and registers the RTC.

Read paths fail if RTC is disabled. Time reads fetch `RTC_REAL_TIME`, convert gray code if needed, and call `rtc_time64_to_tm()`. Setting time enables the RTC if needed, converts requested seconds to binary or gray, and writes `RTC_COUNTER_REG`. Alarm setup enables alarm/masks, writes absolute alarm seconds, and alarm enable toggles control and mask bits. Offset handling translates ppb-like values into match-counter plus insert/swallow settings. The IRQ handler clears alarm state and reports `RTC_AF | RTC_IRQF`.

## Dependencies
- MMIO regmap, bitfield helpers, clocks, delay, platform resources, PM wake, and RTC core.
- OF compatibles `"amlogic,a4-rtc"` and `"amlogic,a5-rtc"` select gray-code behavior.

## Integration Points
- Uses clock names `"osc"` and `"sys"` from DT.
- Wake-capable suspend/resume calls `enable_irq_wake()` and `disable_irq_wake()`.
- Offset correction integrates with the generic `rtc_read_offset()` / `rtc_set_offset()` core APIs.

## Risks
- RTC operations return `-EINVAL` while disabled except set_time, so callers must set time before useful alarm/offset reads.
- Gray-code conversion must match SoC config; wrong compatible corrupts time/alarm programming.
- Offset calculation divides by `abs(offset)` and has finite match-counter range; very small offsets can be rejected.
- Oscillator initialization depends on exact 24 MHz or 32 kHz clock rates.

## Test/Build Signals
- Build requires common clock, regmap MMIO, and RTC support.
- Runtime signals include invalid clock configuration and dev_dbg time/alarm values.
- Tests should cover A4 gray-coded and A5 binary modes, first set_time enabling, alarm IRQ clear, offset set/read signs, oscillator selection, and wake suspend/resume.
