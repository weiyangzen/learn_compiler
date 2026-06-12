# Research: sources/linux/drivers/rtc/rtc-at91rm9200.c

## Purpose
`rtc-at91rm9200.c` drives the calendar RTC found in AT91RM9200, AT91SAM9x5, SAMA5Dx, and SAM9x60 variants. It supports BCD time/date, month/date/time alarms, optional correction offset, shadow interrupt masks for broken IMR hardware, and suspend wake event caching.

## Important APIs And Data Structures
- `struct at91_rtc_config` selects shadow IMR and correction support by compatible.
- Static globals hold mapped registers, IRQ, slow clock, completions, locks, shadow IMR, suspend state, cached events, and config.
- `at91_rtc_ops` provides time/alarm; `sama5d4_rtc_ops` adds read/set offset.
- `at91_rtc_decodetime()` converts time/calendar or alarm registers into `rtc_time`.

## Control Flow
Probe selects config from OF, maps registers, enables the slow clock, clears 12-hour mode, disables all interrupts, requests the shared/conditional-suspend IRQ, enables wake capability, assigns ops based on correction support, declares range 1900-2099, registers the RTC, and enables second-event interrupts to prime the update-ready completion.

Setting time waits for update readiness, requests time/calendar update stop, enables ACKUPD interrupt and waits for completion, writes BCD time/date registers, clears second event, restarts the calendar, and re-enables second event. Alarm setup disables alarm IRQ, writes time alarm and calendar alarm with enable bits, and optionally enables alarm interrupt. Offset callbacks translate between ppb and the RTC mode register correction fields. The IRQ handler masks status with IMR/shadow, completes update events, clears status, reports RTC events when active, or caches events and wakes the system during suspend.

## Dependencies
- Atmel/Microchip RTC register layout, slow clock, MMIO, BCD, bitfield, completions, spinlocks, suspend, and RTC core.
- OF compatibles select per-SoC behavior.
- Shared IRQ support with `IRQF_SHARED | IRQF_COND_SUSPEND`.

## Integration Points
- Compatible strings include `"atmel,at91rm9200-rtc"`, `"atmel,at91sam9x5-rtc"`, `"atmel,sama5d4-rtc"`, `"atmel,sama5d2-rtc"`, and `"microchip,sam9x60-rtc"`.
- Uses the generic RTC offset API on correction-capable variants.
- Exposes wake capability and caches alarm/update events over suspend.

## Risks
- This driver uses static global state, so it effectively assumes one hardware instance.
- Set-time depends on second-event and ACKUPD completions; interrupt masking bugs can deadlock callers waiting for completion.
- Some variants need shadow IMR because hardware IMR is unreliable; wrong compatible data can lose interrupts.
- Alarm year is unavailable and returned as `-1`, relying on core alarm normalization.

## Test/Build Signals
- Build should cover correction and non-correction compatibles.
- Runtime signals include `"AT91 Real Time Clock driver."`, IRQ-in-use errors, and slow clock failures.
- Tests should cover set_time completion flow, alarm year normalization, suspend wake event caching, offset limits, and shadow IMR behavior.
