# Research: sources/linux/drivers/rtc/rtc-snvs.c

## Purpose
This file implements the Freescale/NXP SNVS low-power RTC driver. It manages the secure low-power counter, alarm target, wake IRQ, optional SNVS clock, and legacy or syscon-backed register access.

## Important APIs and Data Structures
`struct snvs_rtc_data` holds the RTC device, regmap, LP register offset, IRQ, and clock. The RTC class operations provide time and alarm read/write plus alarm IRQ enable. Helpers read the split 47-bit low-power secure real-time counter and synchronize writes to the 32 kHz domain.

## Control Flow
Probe allocates the RTC device, obtains a syscon regmap from the `regmap` phandle or falls back to direct MMIO regmap, gets the IRQ and optional `snvs-rtc` clock, initializes glitch detect, clears status, enables the RTC, sets wake IRQ support, requests a shared alarm IRQ, and registers the RTC. Reads enable the clock, read a stable counter snapshot, shift out 15 subsecond bits, and convert seconds to `rtc_time`. Setting time disables the RTC, writes the low and high counter parts, then re-enables it. Alarm programming disables alarm enable, waits for LP sync, writes `LPTAR`, clears status, and calls alarm IRQ enable. The IRQ handler disables the one-shot alarm, reports `RTC_AF`, and clears status.

## Dependencies
Dependencies include `syscon_regmap_lookup_by_phandle()`, optional direct MMIO regmap, clock API, PM wake IRQ support, OF compatible `fsl,sec-v4.0-mon-rtc-lp`, and RTC core helpers.

## Integration Points
The driver integrates with SNVS MFD/syscon nodes and the RTC core as platform driver `snvs_rtc`. Wake integration uses `dev_pm_set_wake_irq()`.

## Risks
Clock enable error paths in `set_time()` and `set_alarm()` must avoid leaving the clock enabled or RTC disabled. Counter reads can see inconsistent MSW/LSW states, so retry thresholds are important. The range is limited to 32-bit seconds despite a wider subsecond counter. Legacy DT fallback is supported but warns that old DTS should be updated.

## Test and Build Signals
Build with `CONFIG_RTC_DRV_SNVS` and syscon/regmap support. Runtime validation should cover stable counter reads under rollover, alarm one-shot behavior, wake IRQ setup, old-DTS MMIO fallback, and suspend/resume noirq clock gating.
