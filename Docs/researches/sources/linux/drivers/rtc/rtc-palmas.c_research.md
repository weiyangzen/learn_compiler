# Research: sources/linux/drivers/rtc/rtc-palmas.c

## Purpose
This driver supports RTC blocks in TI Palmas/TPS65913/TPS65914 PMICs. It provides BCD time, full-date alarms, PMIC interrupt handling, optional backup-battery charging setup, and wake support.

## Important APIs/Data Structures
- `struct palmas_rtc` stores the RTC device, device pointer, and IRQ.
- `PALMAS_NUM_TIME_REGS` covers the contiguous seconds-through-years register block.
- `palmas_rtc_ops` exposes read/set time, read/set alarm, and alarm IRQ enable.
- Parent MFD helpers `palmas_read()`, `palmas_write()`, `palmas_bulk_read()`, `palmas_bulk_write()`, and `palmas_update_bits()` perform register access.

## Control Flow
Probe reads optional device-tree backup-battery charging properties, allocates state, clears pending RTC interrupts, configures backup-battery charging if requested, starts the RTC, obtains the IRQ, initializes wakeup, registers the RTC, and requests a threaded low-triggered IRQ. Time read latches current time via `GET_TIME` before bulk-reading and decoding BCD fields. Time set stops the RTC, writes BCD time registers, and restarts it. Alarm set disables the alarm interrupt, writes BCD alarm registers, then re-enables if requested. IRQ handling clears PMIC RTC status and reports `RTC_AF`.

## Dependencies
The driver depends on the Palmas MFD core, platform child devices, OF properties, PM sleep IRQ wake helpers, and RTC APIs.

## Integration Points
Compatible string is `ti,palmas-rtc`; module alias is `palmas_rtc`. Device wakeup is enabled at probe, and suspend/resume toggles IRQ wake when allowed.

## Risks
`platform_get_irq()` result is not checked before request, so negative IRQ errors may flow into `devm_request_threaded_irq()`. Time set semantics around `PALMAS_RTC_CTRL_REG_STOP_RTC` rely on the parent definitions; the code writes zero to stop and the bit to start. Backup-battery charging settings directly modify PMU control registers based on DT booleans.

## Test/Build Signals
Build with Palmas MFD, platform, OF, PM sleep, and RTC support. Runtime tests should validate latch reads, stop/write/start time setting, alarm IRQ clear/report, backup-battery property effects, IRQ wake on suspend, and graceful failure when parent register access fails.
