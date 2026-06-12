# Research: sources/linux/drivers/rtc/rtc-lpc24xx.c

## Purpose
This file provides an RTC class driver for NXP LPC178x, LPC18xx, LPC408x, and LPC43xx style RTC hardware. It supports calendar time, a full-date alarm, and alarm IRQ reporting.

## Important APIs and Data Structures
`struct lpc24xx_rtc` stores the MMIO base, RTC device, and two clocks: the RTC clock and register clock. `lpc24xx_rtc_ops` provides read/set time and alarm operations. Register macros cover consolidated time registers, per-field time registers, alarm registers, interrupt status, clock control, and alarm mask control.

## Control Flow
Probe maps MMIO, gets and enables both required clocks, clears pending interrupts, enables the counter, requests the platform IRQ, and registers the RTC device. `read_time` reads the consolidated time registers `CTIME0..2` and decodes fields. `set_time` disables the counter during updates, writes individual calendar fields, then re-enables counting. Alarm programming disables alarm matching, writes all alarm fields, and re-enables matching if requested. The IRQ handler checks alarm status, disables the alarm after firing, clears interrupt status, and reports an RTC alarm event.

## Dependencies
The driver depends on platform MMIO and IRQ resources, two named clocks, RTC core, OF matching for `nxp,lpc1788-rtc`, and standard MMIO helpers.

## Integration Points
It is a platform driver named `lpc24xx-rtc`. Clock names `rtc` and `reg` must be supplied by the platform. The alarm path uses the hardware alarm mask register, where zero means all alarm fields participate and `0xff` disables alarm comparison.

## Risks
The code writes `tm_mon` directly to the hardware month register and reads `CT1_MONTH` directly to `tm_mon`; this relies on this hardware/register convention and differs from drivers that adjust 1-based months. `read_alarm()` sets `pending` using `RTCCIF`, while the interrupt handler checks `RTCALF`, so status interpretation deserves scrutiny. There is no explicit RTC range assignment.

## Test and Build Signals
Build requires the platform driver, OF match table, clocks, and RTC core. Runtime checks should cover clock enable/disable on probe/remove, valid time after set/read, alarm delivery and auto-disable, and absence of stale interrupt flags after probe.
