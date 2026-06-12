# Research: sources/linux/drivers/rtc/rtc-tps65910.c

## Purpose
This file implements the RTC driver for the TI TPS65910 PMIC. It supports BCD calendar time, alarm interrupts, wakeup configuration, and RTC offset calibration through the RTC core.

## Important APIs and Data Structures
`struct tps65910_rtc` stores the RTC device and IRQ. Register-count macros cover the time/alarm and compensation windows. Calibration helpers convert between TPS65910 compensation register units and RTC ppb offset values. `tps65910_rtc_ops` includes time, alarm, alarm IRQ, and offset callbacks.

## Control Flow
Probe gets parent PMIC state, allocates private data and RTC device, clears pending status, enables the RTC digital power domain, starts the RTC, requests the IRQ if available, configures wake capability based on `wakeup-source`, clears alarm feature when no IRQ is present, sets range 2000-2099, and registers the RTC. Reading time latches counter registers with `GET_TIME`, bulk-reads BCD registers, and rebases month/year. Setting time stops the RTC, bulk-writes BCD registers, and restarts it. Alarm setting disables alarm interrupt, bulk-writes alarm BCD registers, and re-enables if requested. The IRQ handler reads and clears status and reports `RTC_AF`. Offset methods use the compensation registers and automatic compensation enable bit.

## Dependencies
Dependencies include the TPS65910 MFD regmap and register definitions, platform child device, optional IRQ, device property API, RTC core, BCD helpers, and PM sleep helpers.

## Integration Points
The driver integrates with the PMIC parent via `dev_get_drvdata(dev->parent)` and regmap. It exposes standard RTC offset calibration and wakeup behavior through RTC and PM frameworks.

## Risks
The date range assumes 2000-2099. If the IRQ request fails, the driver still registers without alarm support, so consumers must observe feature bits. Offset sign is intentionally inverted relative to compensation register math. Probe writes `RTC_CTRL_STOP_RTC` as part of enabling operation; register semantic changes would be high risk.

## Test and Build Signals
Build with TPS65910 MFD support. Runtime tests should include BCD time read/write, alarm IRQ delivery and no-IRQ fallback, wakeup-source DT behavior, offset read/write range checks, compensation sign correctness, suspend/resume IRQ wake, and status clear on probe and IRQ.
