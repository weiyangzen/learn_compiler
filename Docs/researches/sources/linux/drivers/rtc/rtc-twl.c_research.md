# Research: sources/linux/drivers/rtc/rtc-twl.c

## Purpose
This file provides the RTC driver for TI TWL4030/TWL5030/TWL6030/TPS659x0 PMIC families. It adapts variant-specific RTC register layouts to the Linux RTC core and also registers small battery-backed NVMEM regions exposed by the PMIC.

## Important APIs/Data Structures
- `enum twl_class` distinguishes TWL4030 and TWL6030 behavior.
- `twl4030_rtc_reg_map` and `twl6030_rtc_reg_map` translate logical RTC register IDs to PMIC offsets.
- `struct twl_rtc` holds the RTC device, reg map, cached interrupt enable bits, wake state, PM sleep state, and chip class.
- `twl_rtc_ops` exposes time, alarm, and alarm IRQ callbacks.
- `twl_nvram_read()` and `twl_nvram_write()` bridge RTC-owned NVMEM registration to TWL I2C module reads and writes.

## Control Flow
Probe requires an OF node and an IRQ, selects the register map based on `twl_class_is_4030()` or `twl_class_is_6030()`, clears power-up and pending alarm status, unmasks TWL6030 interrupt routing, starts the RTC, disables stale interrupts, initializes the cached interrupt mask, registers the RTC, requests the threaded IRQ, and registers secured/backup NVMEM areas. Time reads latch a coherent snapshot by setting `GET_TIME`; TWL6030 also toggles `RTC_V_OPT` and restores the original control register afterward. Time writes stop the RTC, bulk-write BCD second through year fields, and restart it. Alarm writes disable the alarm IRQ, bulk-write the alarm fields, and re-enable if requested. The interrupt handler reads status, maps alarm versus periodic event to RTC core flags, clears alarm status, performs the TWL4030 extra PWR ISR read workaround, and reports the event.

## Dependencies
The file depends on TWL MFD APIs (`twl_i2c_read`, `twl_i2c_write`, TWL class helpers, TWL6030 interrupt mask helpers), RTC core, NVMEM registration through RTC helpers, platform IRQs, OF matching, BCD conversion, and PM sleep hooks.

## Integration Points
The platform driver name is `"twl_rtc"` with OF compatible `"ti,twl4030-rtc"`. It is normally instantiated by TWL MFD/platform code. Alarm IRQ wake behavior is tied to `device_can_wakeup()` and `enable_irq_wake()`. RTC userspace sees standard RTC operations plus registered NVMEM cells/regions.

## Risks
The interrupt-enable state is cached in `rtc_irq_bits`; missed writes or resume restoration errors could desynchronize software and hardware. TWL4030 interrupt clearing includes a documented workaround that may accidentally clear unrelated power interrupts. The driver assumes years are in the 21st century by adding 100 to the two-digit RTC year. Variant register maps must remain correct or bulk time/alarm reads write the wrong registers.

## Test/Build Signals
Build signals are `CONFIG_RTC_DRV_TWL` style RTC/MFD integration and TWL header availability. Runtime signals include warnings for power-up reset or pending alarm, working `/dev/rtc*` time/alarm operations, NVMEM region creation, threaded IRQ delivery, and correct suspend/resume masking of timer interrupts.
