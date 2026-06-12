# Research: sources/linux/drivers/rtc/rtc-mt6397.c

## Purpose
This driver exposes RTC functionality in MediaTek MT6397-family PMICs. It uses the parent PMIC regmap to provide time reads/writes, one-shot alarms, and wake-capable interrupt handling.

## Important APIs/Data Structures
- `struct mt6397_rtc` is defined by the included MediaTek RTC header and is used for regmap, base address, IRQ, lock, data, and RTC device state.
- `struct mtk_rtc_data` selects the write-trigger register offset for MT6397 or MT6358-style PMICs.
- `mtk_rtc_ops` provides read/set time and read/set alarm operations.
- `mtk_rtc_write_trigger()` commits pending PMIC RTC register writes and polls `RTC_BBPU_CBUSY`.

## Control Flow
Probe obtains the parent `mt6397_chip`, allocates RTC state, reads the MMIO resource start as the PMIC RTC base offset, gets match data, obtains the IRQ, initializes the mutex, allocates an RTC, requests a threaded high-triggered IRQ, marks wakeup capable, sets range/start-time metadata, and registers. Time reads bulk-read time registers under mutex and repeat if seconds rolled backward. Time writes bulk-write all fields, then trigger. Alarm reads fetch IRQ enable, pending power-on alarm status, and alarm registers. Alarm writes preserve masked fields, optionally program alarm registers, set day-of-week mask and one-shot alarm enable, then trigger.

## Dependencies
The driver depends on the parent MT6397 MFD core, regmap, PMIC RTC header constants, platform resources, OF match data, and RTC core APIs.

## Integration Points
Compatible strings cover MT6323, MT6357, MT6358, and MT6397 variants. Wake is integrated via `device_init_wakeup()` and PM sleep `enable_irq_wake()`/`disable_irq_wake()`. RTC range is 1900 through end of 2027 with a configured start-time adjustment.

## Risks
Correct behavior depends on external header register offsets and PMIC regmap semantics. `mtk_rtc_set_time()` increments fields in the caller's `rtc_time` structure before writing. Alarm enabling is through one-shot bits, but there is no separate `.alarm_irq_enable` op in this driver. Range ending in 2027 is a functional limitation.

## Test/Build Signals
Build requires the MT6397 MFD and RTC headers. Runtime checks should validate variant match data, write-trigger polling, alarm one-shot delivery and disabling, wake from suspend, and correct month/weekday rebasing.
