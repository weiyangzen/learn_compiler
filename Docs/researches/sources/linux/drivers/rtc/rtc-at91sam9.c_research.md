# Research: sources/linux/drivers/rtc/rtc-at91sam9.c

## Purpose
`rtc-at91sam9.c` implements an RTC using the AT91SAM9 real-time timer plus a backup general-purpose register. The RTT provides a seconds counter that can be reset but not directly written; the GPBR stores the base epoch offset.

## Important APIs And Data Structures
- `struct sam9_rtc` stores RTT MMIO, RTC device, interrupt mask, GPBR regmap/offset, IRQ, slow clock, suspend/event state, and lock.
- RTT registers include mode, alarm, value, and status.
- `ALARM_DISABLED` marks no programmed alarm in the RTT alarm register.
- `at91_rtc_ops` implements time, alarm, proc output, and alarm IRQ enable.

## Control Flow
Probe maps RTT registers, parses `atmel,rtt-rtc-time-reg` to find the GPBR regmap and offset, enables the slow clock, programs the RTT prescaler to 1 Hz if needed, disables interrupts, allocates the RTC, requests the shared conditional-suspend IRQ, warns if GPBR offset is zero, and registers the RTC.

Read time fails with `-EILSEQ` until the GPBR base is nonzero, then rereads the RTT counter to cross clock domains and returns base plus counter. Set time disables RTT interrupts, writes the new base as requested seconds plus one, adjusts any pending alarm relative to the new base, resets the RTT counter, and restores mode bits. Alarm set/read translate between absolute seconds and RTT-relative alarm values. The IRQ path reads-and-clears status once, caches alarm/update events, masks interrupts during suspend wake, or flushes events to the RTC core when active.

## Dependencies
- AT91 RTT hardware, syscon/regmap GPBR access, slow clock, MMIO, OF phandle parsing, suspend APIs, and RTC core.
- Proc integration through the `.proc` callback consumed by `proc.c`.

## Integration Points
- OF compatible `"atmel,at91sam9260-rtt"`.
- Requires a DT phandle to the backup register used for the time base.
- Provides `/proc/driver/rtc` `update_IRQ` output when selected as hctosys.
- Wake behavior masks increment interrupts so only alarms wake from suspend.

## Risks
- A zero GPBR base means time is considered unset and read/alarm operations fail.
- Resetting the RTT on set_time requires careful alarm rebasing; mistakes can move or disable alarms unexpectedly.
- Reading RTT status clears it, so only the IRQ handler should read `SR`.
- Shared IRQ plus suspend masking means event caching must remain under the spinlock.

## Test/Build Signals
- Build requires syscon/regmap and AT91 platform support.
- Runtime signals include `"SET TIME!"` warning when GPBR is zero and invalid slow clock errors.
- Tests should cover unset-time failure, set_time alarm rebasing forward/backward, proc output, shared IRQ handling, suspend wake with alarm, and prescaler reinitialization.
