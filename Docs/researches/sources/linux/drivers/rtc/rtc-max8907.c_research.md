# Research: sources/linux/drivers/rtc/rtc-max8907.c

## Purpose
This file implements the RTC driver for the Maxim MAX8907 PMIC. It supports BCD timekeeping, alarm0 programming, and alarm IRQ reporting through the parent MFD/regmap infrastructure.

## Important APIs and Data Structures
`struct max8907_rtc` stores the parent PMIC pointer, RTC regmap, RTC device, and IRQ. `regs_to_tm()` and `tm_to_regs()` translate between MAX8907 register arrays and `struct rtc_time`, including 12-hour and 24-hour handling. `max8907_rtc_ops` exposes time and alarm operations.

## Control Flow
Probe obtains the parent MAX8907, uses its RTC regmap, registers the RTC device, maps the alarm0 IRQ through the parent regmap IRQ controller, and requests a threaded IRQ. Time reads and writes bulk-transfer eight RTC registers. Alarm reads and writes bulk-transfer eight alarm registers and use `MAX8907_REG_ALARM0_CNTL` for enable state. The IRQ handler disables alarm0 control and reports `RTC_IRQF | RTC_AF`.

## Dependencies
The driver depends on the MAX8907 MFD header and parent state, regmap, regmap IRQ virtual IRQ lookup, platform device infrastructure, and RTC core.

## Integration Points
It binds as platform driver `max8907-rtc` under the parent MFD. Alarm IRQ mapping uses `MAX8907_IRQ_RTC_ALARM0` from the parent `irqc_rtc`.

## Risks
Alarm IRQ enable is only implemented indirectly by `set_alarm`; `rtc_class_ops` does not include `.alarm_irq_enable`. Alarm enable uses magic control value `0x77` to match selected fields. No explicit RTC range is set. The IRQ handler disables alarm0, so repeated alarms require rearming.

## Test and Build Signals
Build requires MAX8907 MFD, regmap, platform, and RTC support. Runtime checks should cover 12-hour conversion, alarm0 control values, virtual IRQ mapping, alarm auto-disable on IRQ, and parent RTC regmap availability.
