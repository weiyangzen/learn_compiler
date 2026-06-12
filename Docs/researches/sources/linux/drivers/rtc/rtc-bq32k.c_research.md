# Research: sources/linux/drivers/rtc/rtc-bq32k.c

## Purpose
`rtc-bq32k.c` implements an I2C RTC class driver for the TI BQ32000/BQ32K clock. It exposes basic wall-clock read/write operations, handles oscillator-stop/failure status, and optionally configures the chip's backup-battery trickle charger.

## Important APIs/Data Structures
The main private layout is `struct bq32k_regs`, a packed view of the seven time registers from seconds through year. Driver operations are `bq32k_rtc_read_time()` and `bq32k_rtc_set_time()` behind `bq32k_rtc_ops`. Low-level access is centralized in `bq32k_read()` and `bq32k_write()`. The driver also defines a writable sysfs attribute, `trickle_charge_bypass`, for the `BQ32K_TCFE` bit in `BQ32K_CFG2`.

## Control Flow
Probe verifies raw I2C support, clears the `BQ32K_STOP` bit if the oscillator was halted, warns on `BQ32K_OF`, applies optional device-tree trickle charger settings, registers the RTC device, and creates the sysfs attribute. Time reads fetch all time registers, reject data if oscillator failure is set, convert BCD fields, and account for the century flag. Time writes encode BCD fields, enable century tracking, and set the century bit for years >= 2000.

## Dependencies
The file depends on the I2C core, RTC class framework, BCD helpers, device-tree properties, sysfs device attributes, and `kstrtoint()` parsing. It is matched by I2C id `bq32000` or OF compatible `ti,bq32000`.

## Integration Points
The driver registers as an `i2c_driver` named `bq32k`. Userspace interacts through the RTC class device and the `trickle_charge_bypass` sysfs file. Device-tree properties `trickle-resistor-ohms` and `trickle-diode-disable` control charger setup.

## Risks
The custom I2C block write uses a fixed `MAX_LEN` buffer and assumes callers stay within the chip's register span. Trickle charging has electrical consequences; invalid resistor/diode combinations are rejected, but probe ignores the return value from `trickle_charger_of_init()`. An oscillator failure makes reads invalid until userspace sets time. The weekday and century encodings are chip-specific and can shift dates if changed incorrectly.

## Test/Build Signals
Build coverage requires I2C, RTC, OF, and sysfs support. Runtime signals include successful probe, warning logs for halted or failed oscillators, valid `hwclock` read/write behavior, correct 2000/1900 century handling, and `trickle_charge_bypass` reflecting and updating `BQ32K_CFG2`.
