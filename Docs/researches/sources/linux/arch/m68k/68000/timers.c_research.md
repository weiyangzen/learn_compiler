# Research: sources/linux/arch/m68k/68000/timers.c

## Purpose
Implements the hardware timer, clocksource, and minimal RTC readout for 68VZ328-class non-MMU systems.

## Important APIs/Data Structures
Defines `hw_timer_init()`, `m68328_hwclk()`, IRQ handler `hw_tick()`, clocksource reader `m68328_read_clk()`, static `m68328_clk`, and tick accumulator `m68328_tick_cnt`. Uses timer registers such as `TCTL`, `TPRER`, `TCMP`, `TCN`, `TSTAT`, and `RTCTIME`.

## Control Flow
Compile-time board options choose timer source and prescaler constants. `hw_timer_init()` disables Timer 1, requests the timer IRQ, programs compare/prescaler/source bits, enables the timer, and registers the clocksource. Each interrupt clears timer status, advances the accumulated tick count, and calls `legacy_timer_tick(1)`. `m68328_hwclk()` only supports reads and decodes `RTCTIME` into a partially filled `rtc_time`.

## Dependencies
Depends on DragonBall timer/RTC register definitions, generic clocksource and IRQ APIs, and the machine hook wiring from `m68328.c`.

## Integration Points
Installed as `mach_sched_init` and `mach_hwclk` for supported boards. The generic timer framework sees it through `request_irq()` and `clocksource_register_hz()`.

## Risks
Timer constants are board-specific and partly heuristic, especially for XCopilot. The RTC helper fabricates date fields and ignores writes, so callers must tolerate a very limited clock implementation. Error handling after `request_irq()` only logs and continues.

## Test/Build Signals
Built as part of the 68000 object set. Runtime signals are stable jiffies, monotonic clocksource reads, and sane RTC readouts on supported boards.
