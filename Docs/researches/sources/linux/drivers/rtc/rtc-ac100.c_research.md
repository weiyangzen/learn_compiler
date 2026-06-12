# Research: sources/linux/drivers/rtc/rtc-ac100.c

## Purpose
`rtc-ac100.c` drives the RTC block in the X-Powers AC100 MFD and also registers its RTC-derived clock outputs. It supports BCD time/alarm operations over a limited 1970-2069 range, alarm IRQ delivery, and three configurable clock-output providers.

## Important APIs And Data Structures
- `struct ac100_rtc_dev` stores the RTC, parent device, regmap, IRQ, clock-output state, fixed 32 kHz clock, and onecell clock data.
- `struct ac100_clkout` wraps `clk_hw`, regmap, and register offset for each output.
- `ac100_clkout_ops` implements prepare, parent selection, rate determination, recalculation, and rate programming.
- `ac100_rtc_ops` implements time, alarm, and alarm IRQ enable callbacks.

## Control Flow
Probe obtains the parent AC100 regmap and IRQ, allocates the RTC, requests a threaded shared IRQ, forces 24-hour mode, disables and clears alarm interrupts, registers the fixed 32 kHz clock and three clock outputs, then registers the RTC.

Time reads bulk-read seven BCD RTC registers and convert from the hardware year offset. Time writes validate the 1970-2069 range, encode BCD fields plus leap-year bit, append an update trigger, and bulk-write eight registers. Alarm reads/writes mirror the full date fields with enable flags and an alarm update trigger, while the IRQ handler locks the RTC, checks/clears alarm status, reports `RTC_AF | RTC_IRQF`, and disables further alarm interrupts.

## Dependencies
- AC100 MFD register definitions and regmap.
- Common clock framework, OF clock provider APIs, BCD, interrupts, platform device, and RTC core.
- Device tree clock parent and optional `clock-output-names`.

## Integration Points
- Platform child compatible `"x-powers,ac100-rtc"`.
- Exposes clocks named `ac100-cko1-rtc`, `ac100-cko2-rtc`, and `ac100-cko3-rtc` unless overridden.
- Parent clocks include the internally registered `ac100-rtc-32k` and an external ADDA 4 MHz parent name from DT.
- RTC alarm status is consumed through the standard RTC core after driver IRQ reporting.

## Risks
- Clock-output rate code must handle orphan parents; incorrect DT clock parent names can make clock registration fail and prevent RTC registration.
- Year range validation is local and rejects outside 1970-2069 despite generic RTC core supporting wider dates.
- Alarm enable bits are encoded into each alarm field; missing one field would produce partial-match behavior.
- IRQ handler always returns `IRQ_HANDLED` after lock path, so unexpected status reads need careful debugging.

## Test/Build Signals
- Build requires common clock and AC100 MFD support.
- Runtime signals include clock registration failures, IRQ request failures, and range error logs for time/alarm setting.
- Tests should cover clock output parent/rate programming, 24-hour mode setup, full date alarm matching, interrupt clear/disable, and year-range boundaries.
