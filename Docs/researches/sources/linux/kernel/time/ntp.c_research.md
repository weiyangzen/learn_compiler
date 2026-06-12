# Research: sources/linux/kernel/time/ntp.c

## Purpose
`ntp.c` implements kernel NTP state management: PLL/FLL frequency and phase adjustment, tick length calculation, leap second handling, `adjtimex()` state transfer, optional PPS discipline, and optional periodic synchronization of the hardware clock.

## Important APIs/Data Structures
The main state is `struct ntp_data`, with tick length/base, status/state, phase offset, PLL constant, max/estimated error, scaled frequency, reference time, adjtime adjustment, boot-time tick adjustment, next leap second, and optional PPS statistics. The array `tk_ntp_data[TIMEKEEPERS_MAX]` stores one state object per timekeeper. Public functions include `ntp_clear()`, `ntp_tick_length()`, `ntp_get_next_leap()`, `second_overflow()`, `ntp_adjtimex()`, optional `ntp_notify_cmos_timer()`, optional `__hardpps()`, and `ntp_init()`.

## Control Flow
`ntp_init()` clears each state object and initializes CMOS/RTC sync if configured. `ntp_adjtimex()` either handles `ADJ_ADJTIME` separately or processes mode bits for status, nano/micro units, frequency, max/est error, time constant, TAI, phase offset, and tick length. It fills the returned timex values, maps error status to `TIME_ERROR`, and adjusts leap-second reporting around pending insert/delete events.

`second_overflow()` runs once per second from timekeeping. It advances the leap-second state machine, grows maxerror, resets `tick_length` to base, applies a chunk of pending phase offset, decrements PPS validity, and drains `time_adjust` in bounded per-second chunks.

Optional CMOS/RTC sync schedules an hrtimer around the RTC set offset, queues work, checks the fuzzy nanosecond window, adjusts for local persistent clocks, and tries legacy and RTC-class update paths.

## Dependencies
The file depends on timex constants, timekeeping internals, hrtimers, workqueues, jiffies, RTC APIs, audit hooks, persistent clock state, and optional PPS configuration.

## Integration Points
Timekeeping calls `ntp_tick_length()`, `second_overflow()`, and `ntp_get_next_leap()`. Syscall/adjtimex plumbing calls `ntp_adjtimex()`. PPS producers call `__hardpps()`. RTC synchronization is triggered by `ntp_notify_cmos_timer()` after synchronization or offset changes.

## Risks
Scaled NTP arithmetic must avoid overflow and maintain unit correctness across nanosecond and microsecond modes. Leap-second transitions depend on day-boundary calculations and status bits. `ADJ_ADJTIME` is intentionally independent from normal NTP adjustment. PPS discipline has multiple rejection paths for bad jitter, wander, and long intervals. Hardware clock sync must avoid writing at the wrong phase.

## Test/Build Signals
Build guards include `CONFIG_NTP_PPS`, `CONFIG_GENERIC_CMOS_UPDATE`, and `CONFIG_RTC_SYSTOHC`. Runtime signals include correct `adjtimex()` return/status fields, leap insert/delete notices, bounded `time_adjust` convergence, RTC sync retry behavior, and PPS diagnostic messages for jitter/wander/error.
