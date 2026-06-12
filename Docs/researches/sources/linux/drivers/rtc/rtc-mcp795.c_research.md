# Research: sources/linux/drivers/rtc/rtc-mcp795.c

## Purpose
This file implements a SPI RTC driver for Microchip MCP795 devices. It supports RTC time, alarm0 with IRQ/wakeup when an SPI IRQ is present, oscillator control, and silicon-issue workarounds during date/month writes.

## Important APIs and Data Structures
SPI helpers `mcp795_rtcc_read()`, `mcp795_rtcc_write()`, and `mcp795_rtcc_set_bits()` access RTCC registers. Oscillator helpers stop/start the RTC while preserving the external oscillator bit. `mcp795_rtc_ops` exposes read/set time, read/set alarm, and alarm IRQ enable operations.

## Control Flow
Probe configures SPI mode 0 and 8-bit words, starts the oscillator, clears 12-hour mode, registers the RTC, and if an IRQ exists, clears pending alarm state, requests a falling-edge threaded IRQ, and enables wakeup. Setting time stops the oscillator, reads existing registers to preserve control bits, updates BCD fields, writes seconds through date separately from month/year to avoid a known silicon issue, then restarts the oscillator. Alarm setup rejects past alarms and alarms at least one year away, disables alarm0, preserves configuration bits, writes alarm fields, selects full date/time match, and enables alarm0 if requested. IRQ handling disables alarm0 and reports `RTC_AF`.

## Dependencies
The driver depends on SPI, RTC core, BCD helpers, OF/SPI ID matching, delays for oscillator status polling, and optional SPI IRQ wiring.

## Integration Points
It binds to SPI ID `mcp795` and OF compatible `maxim,mcp795` as named in this source. Wakeup support is enabled only when `spi->irq` is available and the threaded IRQ request succeeds.

## Risks
`mcp795_set_time()` mutates `tim->tm_year` when it is greater than 100. Alarm range logic uses `is_leap_year(alm->time.tm_year)`, where `tm_year` is years since 1900, so leap-year interpretation should be reviewed. If oscillator stop succeeds but a later write fails, restart may not happen on that error path. Alarm reads do not populate enabled or pending state.

## Test and Build Signals
Build requires SPI, OF optional matching, and RTC. Runtime checks should include oscillator stop/start and EXTOSC preservation, date/month silicon workaround writes, alarm rejection for past and too-distant times, falling-edge IRQ delivery and auto-disable, and wakeup behavior.
