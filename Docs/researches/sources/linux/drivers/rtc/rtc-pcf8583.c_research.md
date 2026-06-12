# Research: sources/linux/drivers/rtc/rtc-pcf8583.c

## Purpose
This file implements an older I2C driver for the PCF8583 RTC and RAM chip. It provides basic RTC read/set operations and uses the chip's RAM to maintain full-year information beyond the hardware's two year bits.

## Important APIs/data structures
`struct pcf8583` stores the RTC device and a cached control register. `struct rtc_mem` describes RAM transfers by location, length, and buffer. `pcf8583_rtc_ops` exposes only `.read_time` and `.set_time`. The helper macros `get_ctrl()` and `set_ctrl()` access the cached control byte from I2C client data.

## Control flow
Probe checks I2C functionality, allocates private data, stores it as client data, and registers an RTC device. Time reads ensure STOP/HOLD are cleared, read six date/time bytes starting at register 1 through raw I2C messages, read RAM bytes for the CMOS year copy, and combine the chip's two year bits with the stored year and century bytes. Time set writes the date/time fields with the STOP bit set, restores control, updates RAM year bytes, and adjusts a checksum byte.

## Dependencies
The driver depends on raw I2C transfers, RTC core registration, BCD conversion, and basic kernel allocation helpers. It does not use regmap, OF matching, alarms, wake IRQs, or nvmem registration despite the chip RAM usage.

## Integration points
The I2C device ID is `pcf8583`, and module registration is through `module_i2c_driver()`. The RTC core sees a simple time-only device. RAM locations `CMOS_YEAR` and `CMOS_CHECKSUM` are internal integration points for full-year persistence.

## Risks
The full year relies on RAM contents and checksum adjustment; corrupted RAM can produce wrong years. The control register is cached in software and must stay synchronized with hardware writes. `pcf8583_set_datetime()` can write only time or date/time depending on `datetoo`, so callers must preserve intended semantics. Raw transfer return counts are converted to `-EIO`, with limited diagnostics.

## Test/build signals
Build coverage requires I2C and RTC support. Runtime signals include successful registration for an I2C `pcf8583` device, STOP/HOLD recovery warnings, coherent time read/write behavior across year wrap, and RAM checksum updates after setting time.
