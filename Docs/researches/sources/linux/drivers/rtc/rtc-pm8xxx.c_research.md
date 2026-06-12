# Research: sources/linux/drivers/rtc/rtc-pm8xxx.c

## Purpose
This platform driver supports Qualcomm PM8xxx-family PMIC RTC blocks. It exposes raw PMIC seconds counters as Unix time, optionally using a persistent offset in NVMEM or UEFI when direct time setting is not allowed, and supports one-shot alarm interrupts.

## Important APIs/data structures
`struct pm8xxx_rtc_regs` describes per-PMIC register addresses and alarm enable masks. `struct pm8xxx_rtc` stores the RTC device, parent regmap, offset storage state, selected registers, alarm IRQ, and UEFI/NVMEM data. `qcom_uefi_rtc_info` is the packed UEFI variable payload. `pm8xxx_rtc_ops` provides time and alarm operations.

## Control flow
Probe matches PMIC register layout, obtains the parent regmap, optionally gets an alarm IRQ, reads policy from `allow-set-time`, loads offset from NVMEM or UEFI when needed, enables the RTC, allocates the RTC, requests wake-capable alarm IRQ if present, and registers the RTC. Raw reads bulk-read four 8-bit registers and recheck the LSB for carry. Direct set-time disables alarm, disables RTC, writes bytes in hardware-prescribed order, re-enables RTC, then restores alarm. Offset set-time computes `requested_secs - raw_secs`, persists large changes immediately, and defers small drift writes until shutdown. Alarm writes convert requested wall time back to raw seconds by subtracting offset.

## Dependencies
The driver depends on platform devices, OF matching, parent regmap, RTC core, PM wake IRQ, NVMEM consumers, optional EFI variable APIs, unaligned little-endian helpers, and byte-order helpers.

## Integration points
OF compatibles map `qcom,pm8921-rtc`, `qcom,pm8058-rtc`, `qcom,pm8941-rtc`, and `qcom,pmk8350-rtc` to register layouts. The `offset` NVMEM cell and `qcom,uefi-rtc-info` property integrate with persistent time offset storage. The `qcom,no-alarm` property disables alarm IRQ usage. Shutdown persists a dirty offset.

## Risks
Offset arithmetic uses 32-bit seconds and must match the PMIC raw counter range. UEFI offset conversion is between GPS and Unix epochs and can fail if efivars are unavailable. Small drift updates are intentionally deferred, so shutdown behavior matters. The hardware set sequence is strict; reordering can corrupt the counter. Alarm disable also clears alarm registers in `alarm_irq_enable(false)`, which can surprise callers expecting the programmed alarm to remain readable.

## Test/build signals
Build signals include configurations with and without EFI, NVMEM, and alarm IRQ support. Runtime signals include raw read carry handling, successful offset loading from NVMEM/UEFI, `allow-set-time` direct writes, alarm IRQ delivery and status clearing, dirty offset persistence on shutdown, and correct behavior when `qcom,no-alarm` is present.
