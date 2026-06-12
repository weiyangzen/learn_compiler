# Research: sources/linux/drivers/clocksource/timer-ralink.c

## Purpose
This driver exposes the Ralink systick block as a 16-bit MMIO clocksource and a oneshot clockevent that lazily requests its IRQ when enabled.

## Important APIs/Data Structures
`struct systick_device` stores the MMIO base, clockevent, IRQ-requested flag, and an unused scale field. Key APIs are `clocksource_mmio_init()`, `clockevents_register_device()`, `request_irq()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`ralink_systick_init()` maps registers, computes clockevent mult/shift and delta bounds manually, parses the IRQ, registers the clocksource, and finally registers the clockevent device. Entering oneshot mode requests the IRQ if needed and enables the counter; shutdown frees the IRQ and disables the block.

## Dependencies
The file depends on OF MMIO/IRQ parsing and the generic clocksource/clockevents framework.

## Integration Points
It binds to `"ralink,cevt-systick"` and is designed to outrank the MIPS `cevt-r4k` event source via a slightly higher clockevent rating.

## Risks
IRQ lifetime is unusual because the IRQ is requested in `set_state_oneshot()` and freed in shutdown, so repeated mode transitions must remain balanced. The hardware counter is only 16 bits at 50 kHz, limiting range and making accurate min/max delta configuration important.

## Test/Build Signals
Signals include successful clocksource registration at 50 kHz, correct mult/shift calculation prints, and an IRQ request only when the event device is actually armed.
