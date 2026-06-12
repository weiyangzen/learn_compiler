# Research: sources/linux/include/linux/mfd/mt6397/rtc.h

## Purpose

This header defines the MediaTek PMIC RTC register offsets, bit masks, timing constants, variant data, and runtime state structure used by the MT6397-family RTC driver. It abstracts common RTC layout details across MT6358, MT6397, and MT6323-style write-trigger registers.

## Important APIs/Data Structures

Register constants include `RTC_BBPU`, `RTC_IRQ_STA`, `RTC_IRQ_EN`, `RTC_AL_MASK`, `RTC_TC_SEC`, `RTC_AL_SEC`, and `RTC_PDN2`. Bit masks define busy/key bits, alarm and low-power interrupt bits, one-shot alarm enable, day-of-week alarm mask, alarm field masks, and power-on-alarm state. `RTC_WRTGR_MT6358`, `RTC_WRTGR_MT6397`, and `RTC_WRTGR_MT6323` capture variant write-trigger offsets.

`struct mtk_rtc_data` stores variant data, currently the write-trigger register offset. `struct mt6397_rtc` stores the RTC device pointer, access mutex, parent regmap, IRQ number, register base address, and selected variant data. `MTK_RTC_POLL_DELAY_US` and `MTK_RTC_POLL_TIMEOUT` define polling behavior for hardware busy waits.

## Control Flow

The RTC driver uses this header to read current time from sequential registers starting at `RTC_TC_SEC`, using `RTC_OFFSET_*` indices for seconds through year. Alarm programming writes fields starting at `RTC_AL_SEC`, applies the field masks, enables `RTC_IRQ_EN_ONESHOT_AL`, triggers hardware writeback through the variant `wrtgr`, and polls `RTC_BBPU_CBUSY` until clear. IRQ handling reads `RTC_IRQ_STA` and checks `RTC_IRQ_STA_AL` or `RTC_IRQ_STA_LP`.

## Dependencies

The header includes `<linux/jiffies.h>`, `<linux/mutex.h>`, `<linux/regmap.h>`, and `<linux/rtc.h>`. It depends on `BIT()`, `HZ`, `jiffies_to_usecs()`, regmap, mutexes, and RTC core types.

## Integration Points

The `struct mt6397_rtc` object integrates the RTC child with the parent PMIC regmap and IRQ supplied by the MFD core. Variant `wrtgr` data lets the same driver support different PMIC register layouts. The alarm and low-power interrupt bits integrate with the Linux RTC alarm API and system wake behavior.

## Risks

The RTC registers are offset from a variant-specific base, so using the wrong `addr_base` or `wrtgr` value can make writes appear successful while not committing to hardware. Polling timeout uses jiffies-derived timing; incorrect busy handling can hang or drop updates. Time and alarm masks are narrow hardware fields, especially the 7-bit year and 4-bit month masks, so conversion code must enforce valid ranges outside this header.

## Test/Build Signals

Build signals include successful compilation of the MediaTek RTC driver with regmap and RTC core headers. Runtime signals include reading stable time values, setting time and alarm, receiving alarm IRQs, clearing interrupt status, and surviving suspend/resume with wake alarms. Variant tests should verify write-trigger behavior on MT6358, MT6397, and MT6323-compatible devices.
