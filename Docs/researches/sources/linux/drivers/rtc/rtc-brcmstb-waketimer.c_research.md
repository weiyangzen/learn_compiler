# Research: sources/linux/drivers/rtc/rtc-brcmstb-waketimer.c

## Purpose
`rtc-brcmstb-waketimer.c` turns the Broadcom STB wake timer block into an RTC device with alarm and wake-from-suspend/poweroff behavior. It uses a seconds counter plus alarm comparator rather than a calendar RTC.

## Important APIs/Data Structures
`struct brcmstb_waketmr` holds the RTC device, MMIO base, wake IRQ, optional alarm IRQ, reboot notifier, clock, input rate, saved alarm time, and alarm state flags. `brcmstb_waketmr_ops` implements time, alarm, and alarm IRQ callbacks. Helper paths include `brcmstb_waketmr_clear_alarm()`, `brcmstb_waketmr_set_alarm()`, `wktmr_read()`, and `brcmstb_waketmr_prepare_suspend()`.

## Control Flow
Probe maps registers, allocates an RTC, marks the device wake-capable, obtains the mandatory wake IRQ, enables the optional clock, requests the wake IRQ, clears stale alarms, optionally requests a separate RTC alarm IRQ, registers a reboot notifier, and registers the RTC. Time reads sample the counter and prescaler; writes set the counter. Alarm programming clears previous state, configures the prescaler for seconds, writes a future alarm value, and then enables/disables the IRQ path. Suspend enables IRQ wake; resume disables wake and clears alarm state; poweroff uses the reboot notifier to arm wake support for S5.

## Dependencies
The driver depends on platform MMIO resources, interrupts, clocks, the RTC framework, PM wakeup APIs, reboot notifiers, and OF compatible `brcm,brcmstb-waketimer`.

## Integration Points
It registers as platform driver `brcmstb-waketimer`. The first IRQ is the wake interrupt; a second IRQ may provide normal RTC alarm delivery. `device_init_wakeup()` and `pm_wakeup_event()` integrate with system suspend and wakeup accounting.

## Risks
IRQ enable/disable balance is subtle because alarm IRQs can be disabled from interrupt context when wakeup is enabled and later re-enabled during clear/enable paths. The code stores alarm times in 32-bit hardware seconds and sets `range_max = U32_MAX`. Clock rate fallback to 27 MHz assumes Broadcom defaults. Alarms programmed in the past are rejected or advanced by one second to avoid immediate stale firing.

## Test/Build Signals
Build requires RTC, PM, clock, reboot, OF, and platform IRQ support. Runtime checks should cover read/write counter behavior, alarm delivery with one and two IRQ configurations, suspend/resume wake enablement, poweroff wake arming, and no IRQ imbalance warnings after expired wake alarms.
