# Research: sources/linux/arch/m68k/atari/time.c

## Purpose
This file implements Atari m68k timekeeping. It wires the MFP timer into the legacy timer tick path, registers a clocksource named `mfp`, and provides two RTC access helpers for MSTE and TT hardware.

## Important APIs/Data Structures
- `DEFINE_SPINLOCK(rtc_lock)`: exported lock used to serialize RTC register access.
- `mfp_timer_c_handler()`: timer interrupt handler that updates `clk_total`, calls `legacy_timer_tick(1)`, and pulses `timer_heartbeat()`.
- `atari_sched_init()`: programs MFP timer C, requests `IRQ_MFP_TIMC`, and registers `atari_clk`.
- `atari_clk`: `struct clocksource` backed by `atari_read_clk()`.
- `atari_mste_hwclk()` and `atari_tt_hwclk()`: machine RTC read/write entry points using `struct rtc_time`.
- `clk_total` and `last_timer_count`: software state used to extend the hardware counter into a monotonic 32-bit clocksource.

## Control Flow
Boot-time setup goes through `atari_sched_init()`, which arms timer C and attaches `mfp_timer_c_handler()`. Each interrupt snapshots the current timer count, advances `clk_total`, and hands a tick to the generic time layer. `atari_read_clk()` combines `clk_total` with the current down-counter value while clamping against `last_timer_count` to avoid non-monotonic wrap artifacts. RTC access splits by machine type: MSTE uses nibble-oriented shadow copies via `mste_read()`/`mste_write()`, while TT uses MC146818-style indexed registers, polls `RTC_UIP`, optionally sleeps, sets `RTC_SET`, then reads or writes calendar fields with BCD and 12h/24h conversions.

## Dependencies
The file depends on Atari-specific hardware globals from `"atari.h"` and interrupt definitions from `<asm/atariints.h>`. It uses generic kernel time APIs such as `clocksource_register_hz()`, `legacy_timer_tick()`, `schedule_timeout_interruptible()`, and RTC constants from `<linux/mc146818rtc.h>`.

## Integration Points
`atari_sched_init()` is meant to be assigned through `mach_sched_init` by Atari machine setup code. `atari_mste_hwclk()` and `atari_tt_hwclk()` are machine RTC callbacks used through `mach_hwclk`. Exporting `rtc_lock` shows other Atari RTC users are expected to share the same serialization primitive.

## Risks
The code relies on tight timing around down-counting hardware and RTC update windows. `atari_tt_hwclk()` mixes polling, sleep, and raw register toggling, so callers in atomic or interrupt-disabled contexts get a busy-wait fallback. Year handling depends on `atari_rtc_year_offset`, and incorrect platform setup there would skew calendar conversion.

## Test/Build Signals
- Built as part of Atari m68k support, not as a standalone module.
- Runtime success signals are a successful `request_irq()` for `IRQ_MFP_TIMC`, a registered `"mfp"` clocksource, and stable RTC reads across repeated accesses.
- There are no self-tests in the file; practical validation is boot-time tick operation and correct wall-clock read/write behavior on MSTE and TT hardware.
