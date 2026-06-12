# Research: sources/linux/drivers/rtc/rtc-88pm80x.c

## Purpose
`rtc-88pm80x.c` is the RTC driver for Marvell 88PM80x PMICs. It represents wall time as a 32-bit hardware counter plus a writable base offset, supports one alarm, and wires PMIC alarm IRQs into the RTC framework.

## Important APIs And Data Structures
- `struct pm80x_rtc_info` stores the parent PMIC, regmap, RTC device, platform device, and IRQ number.
- Register groups include `PM800_RTC_COUNTER*`, `PM800_RTC_EXPIRE1_*` for alarm delta, `PM800_RTC_EXPIRE2_*` for base offset, and `PM800_RTC_CONTROL` bits from the MFD header.
- `pm80x_rtc_ops` implements read/set time, read/set alarm, and alarm IRQ enable.
- `rtc_next_alarm_time()` turns a time-of-day alarm request into the next matching date within 24 hours.

## Control Flow
Reads fetch the base from `EXPIRE2` and the running counter from `COUNTER`, add them, and convert seconds to `rtc_time`. Setting time reads the current counter, subtracts it from requested POSIX seconds, and writes the resulting base to `EXPIRE2`.

Alarm reads combine base plus `EXPIRE1` alarm delta and read enable/pending bits. Alarm setup disables alarm IRQs, recomputes current base/counter time, rolls the requested time-of-day to the next occurrence, writes `EXPIRE1`, clears stale status bits, and optionally enables alarm/wakeup. The threaded PMIC IRQ handler clears/keeps alarm status bits as required and calls `rtc_update_irq(..., RTC_AF)`.

## Dependencies
- Marvell 88PM80x MFD APIs and register definitions.
- Regmap raw read/write/update helpers.
- RTC core conversion, registration, wakeup, and alarm IRQ APIs.
- PM sleep hooks delegate to `pm80x_dev_suspend()` and `pm80x_dev_resume()`.

## Integration Points
- Bound as a platform child named `88pm80x-rtc` from the PMIC MFD.
- Uses `pm80x_request_irq()` / `pm80x_free_irq()` instead of direct `request_irq()`.
- Sets `rtc_dev->range_max = U32_MAX` and stores platform wakeup state in `rtc_dev->dev.platform_data`.
- Enables `PM800_RTC1_USE_XO` so the RTC can free-run in PMIC power-down state.

## Risks
- Regmap calls are not consistently checked, so bus errors can produce stale time or alarm data.
- Alarm logic only rolls time-of-day by one day; callers expecting arbitrary dates rely on the core timer layer to program real one-shot deadlines.
- Base/counter arithmetic is 32-bit-range limited and can wrap around `U32_MAX`.
- The IRQ handler updates control bits before reporting the event; incorrect PMIC bit definitions would break wake/alarm rearming.

## Test/Build Signals
- Build requires the 88PM80x MFD headers and platform child configuration.
- Runtime signals include debug logs for base/counter values and failed PMIC IRQ request messages.
- Tests should cover time set/read round trips, alarm within same day and next day, IRQ delivery, suspend/resume wake, and PMIC power-down clock source selection.
