# Research: sources/linux/drivers/rtc/rtc-ti-k3.c

## Purpose
This file implements the Texas Instruments K3 RTC driver for AM62-class hardware. It supports a 48-bit seconds counter, alarm compare, clock-offset calibration, scratch-register nvmem, unlock and sync-domain fencing, wake IRQs, and erratum handling.

## Important APIs and Data Structures
`struct ti_k3_rtc` stores IRQ, sync timeout, 32 kHz rate, RTC device, regmap, and regmap fields. `enum ti_k3_rtc_fields` and `ti_rtc_reg_fields[]` define field-level access to counter, alarm, IRQ, compensation, unlock, and sync registers. `ti_k3_rtc_ops` includes time, alarm, offset, and alarm IRQ operations. `ti_k3_rtc_nvmem_config` exposes scratch registers.

## Control Flow
Probe maps MMIO, creates regmap and fields, enables `osc32k` and `vbus` clocks, computes sync timeout from the 32 kHz clock, gets the IRQ, allocates the RTC, requests a threaded IRQ, stores driver data, configures hardware, enables wake capability, registers the RTC, and registers nvmem. Configuration unlocks the RTC unless erratum i2327 requires prior bootloader unlock, enables 32 kHz-domain sync, sets freeze-on-LSW-read mode, clears and disables IRQs, and fences writes. Time reads LSW then MSW as required by freeze mode. Time writes raw seconds LSW/MSW and fences. Alarm writes compare registers, fences, then toggles IRQ enable. The IRQ handler waits for a 32 kHz edge, validates status, clears it using raw regmap writes, reloads status from the battery-backed domain, waits for clear, and reports `RTC_AF`.

## Dependencies
Dependencies include MMIO regmap, regmap fields, clocks named `osc32k` and `vbus`, OF compatible `ti,am62-rtc`, SoC matching for i2327 erratum, RTC core, nvmem, and PM wake support.

## Integration Points
The driver integrates with the TI clock tree, SoC revision matching, RTC offset calibration API, RTC nvmem, and system wakeup via alarm IRQ.

## Risks
The i2327 erratum can make the RTC unusable if the bootloader did not unlock it early. Most writes must be fenced across clock domains; missing fences can leave stale or lost state. IRQ clear ordering is race-sensitive with the 32 kHz domain. Non-32768 Hz clocks are warned as potentially misbehaving.

## Test and Build Signals
Build with `CONFIG_RTC_DRV_TI_K3`, regmap field support, clock providers, and nvmem. Runtime tests should cover bootloader-unlocked and normal unlock paths, 48-bit read/write, alarm IRQ and wake, offset read/write limits, scratch nvmem access, suspend/resume reconfiguration after lost context, and IRQ status clear timeouts.
