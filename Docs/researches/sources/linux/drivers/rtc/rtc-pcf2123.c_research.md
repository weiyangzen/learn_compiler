# Research: sources/linux/drivers/rtc/rtc-pcf2123.c

## Purpose
This driver supports the NXP PCF2123 and compatible RV2123 SPI RTCs. It exposes BCD time, minute-resolution alarms, oscillator-stop validation, and clock offset calibration through regmap over SPI.

## Important APIs/Data Structures
- `struct pcf2123_data` stores the RTC device and regmap.
- `pcf2123_regmap_config` sets 8-bit registers, 8-bit values, and PCF2123 read/write flag masks.
- `pcf2123_rtc_ops` provides time, offset, alarm, and alarm IRQ enable operations.
- Offset helpers convert the signed offset/coarse register into parts-per-billion values using `OFFSET_STEP`.

## Control Flow
Probe allocates state, initializes SPI regmap, tries to read time, resets the chip if time read fails, allocates the RTC, optionally requests a threaded IRQ, marks wakeup capable on IRQ success, sets feature flags and range, and registers. Time read bulk-reads seconds through year and fails if `OSC_HAS_STOPPED` is set. Time set stops the counter, writes all BCD time fields, and restarts. Alarm set disables alarm IRQ, clears the alarm flag, writes minute/hour/monthday while disabling weekday match, then reenables based on `alm->enabled`. IRQ handling reads control register 2, clears `CTRL2_AF`, and reports `RTC_AF`.

## Dependencies
The driver depends on SPI, regmap, RTC, OF/SPI ID matching, BCD helpers, and optional IRQ wiring. The hardware requires active-high chip select as noted in the source comment.

## Integration Points
OF compatibles are `nxp,pcf2123`, `microcrystal,rv2123`, and deprecated `nxp,rtc-pcf2123`; SPI IDs mirror those names. The RTC advertises minute alarm resolution and no update interrupt. `set_start_time` is enabled for RTC core initialization behavior.

## Risks
Alarm matching has minute accuracy and disables weekday matching, so sub-minute or weekly behavior is not available. Reset is attempted on invalid time reads, which may hide oscillator-stop causes during probe. IRQ flag clearing errors are not checked in the IRQ handler. Offset conversion saturates and chooses coarse mode for overlapping even values.

## Test/Build Signals
Build with SPI, regmap, OF, and RTC support. Runtime tests should validate active-high SPI wiring, oscillator-stop invalid-time behavior, reset detection, time set/read, offset read/write saturation, minute-resolution alarm delivery, and no-IRQ operation.
