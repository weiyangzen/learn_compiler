# Research: sources/linux/drivers/rtc/rtc-stk17ta8.c

## Purpose
This file implements the Simtek STK17TA8 RTC driver, including BCD calendar access, alarm interrupts, update-style alarm behavior, and battery-backed NVRAM exposure through RTC nvmem.

## Important APIs and Data Structures
`struct rtc_plat_data` holds the RTC device, MMIO base, last read jiffies, IRQ, enabled interrupt bits, cached alarm fields, and spinlock. Register constants map the RTC registers at the end of a 128 KiB memory window and the preceding NVRAM area. `stk17ta8_rtc_ops` provides time and alarm operations.

## Control Flow
Probe maps the device, records the IRQ, clears `RTC_STOP` if needed, warns on power-fail, initializes state, requests a shared IRQ if available, allocates the RTC, registers the NVRAM provider, then registers the RTC. Time writes set `RTC_WRITE`, write BCD date/time and century, then clear write mode. Reads delay if called twice in the same jiffy, set `RTC_READ`, copy BCD fields and century, then clear read mode. Alarm state is cached in driver memory; `stk17ta8_rtc_update_alarm()` writes alarm compare registers, uses `0x80` as wildcard, and enables AIE. IRQ handling reads flags, distinguishes alarm versus update-style event by the seconds-alarm wildcard, and reports RTC events.

## Dependencies
The driver depends on MMIO platform resources, optional IRQ, RTC core, BCD helpers, nvmem support, and platform alias `stk17ta8`.

## Integration Points
It integrates with RTC nvmem through `devm_rtc_nvmem_register()` and with the RTC alarm API when an IRQ is available. Without an IRQ, alarm callbacks return `-EINVAL`.

## Risks
Alarm values are cached, so hardware alarm state may not survive driver reload in a fully reconstructed form. Continuous reads require a jiffy-based delay to avoid stale hardware snapshots. NVRAM read/write directly exposes the memory window before RTC registers. Power-fail warning does not automatically invalidate time.

## Test and Build Signals
Build with `CONFIG_RTC_DRV_STK17TA8`. Runtime checks should cover RTC start when `RTC_STOP` is set, power-fail warning visibility, read/write round trips including century, IRQ-present and IRQ-absent alarm paths, wildcard alarm behavior, and nvmem read/write coverage.
