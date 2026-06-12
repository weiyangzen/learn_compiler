# Research: sources/linux/arch/powerpc/kernel/rtas-rtc.c

## Purpose
`rtas-rtc.c` wraps RTAS real-time-clock services for early boot and runtime callers, including boot-time wallclock acquisition and regular get/set operations.

## Important APIs/Data Structures
- `rtas_get_boot_time()`: boot-only helper returning a `time64_t`.
- `rtas_get_rtc_time(struct rtc_time *rtc_tm)`: fills an RTC structure from RTAS.
- `rtas_set_rtc_time(struct rtc_time *tm)`: writes RTC values through RTAS.
- Shared constants and helpers: `MAX_RTC_WAIT`, `rtas_function_token()`, `rtas_call()`, `rtas_busy_delay_time()`, `get_tb()`, and `tb_ticks_per_usec`.

## Control Flow
- All three routines repeatedly call the relevant RTAS function until either it succeeds, the busy-delay window expires, or an interrupt-context restriction forces an early exit.
- `rtas_get_boot_time()` spins with `udelay()` because it runs during boot.
- `rtas_get_rtc_time()` sleeps with `msleep()` when delay is allowed, but in interrupt context it zeroes the output, warns, and returns immediately if the firmware requests a wait.
- `rtas_set_rtc_time()` similarly loops on busy responses and refuses to sleep in interrupt context, returning `1` in that case.
- Successful reads translate the RTAS fields into either `mktime64()` or `struct rtc_time` members.

## Dependencies
- Depends on RTAS time-of-day tokens and busy-delay semantics, plus PowerPC timebase helpers.
- Uses generic RTC/time conversion helpers and kernel delay primitives.

## Integration Points
- `rtas_get_boot_time()` feeds early platform time initialization.
- The runtime get/set helpers are the architecture-specific RTC backend for RTAS-capable PowerPC systems.

## Risks
- RTAS firmware may request repeated delays; timeout handling is bounded by `MAX_RTC_WAIT` but still depends on accurate timebase calibration.
- The interrupt-context behavior is intentionally degraded for safety, so callers must tolerate zeroed or unchanged time data in that context.

## Test/Build Signals
- Warning messages on read/write failure are the main runtime diagnostics.
- The difference between boot-time spin waiting and runtime sleep waiting is a meaningful behavioral signal that the code is used in both early and normal contexts.
