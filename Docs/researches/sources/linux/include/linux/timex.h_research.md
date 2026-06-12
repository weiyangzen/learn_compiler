# Research: sources/linux/include/linux/timex.h

## Purpose
Declares kernel time-discipline constants, entropy timing helpers, NTP scaling values, adjtimex entry points, PPS hooks, and PIT tick rate.

## Important APIs/Data Structures
Macros include adjtimex mode bits, PLL/FLL shift constants, PPM scaling values, maximum phase/frequency bounds, NTP interval length, and `shift_right()`. APIs include `random_get_entropy_fallback()`, `do_adjtimex()`, `do_clock_adjtime()`, `hardpps()`, and `read_current_timer()`. `random_get_entropy()` defaults to architecture `get_cycles()` or fallback.

## Control Flow
Clock discipline code uses adjtimex inputs to adjust phase and frequency according to PLL/FLL constants. Interrupt/random paths call `random_get_entropy()` cheaply. PPS code calls `hardpps()` with timestamp pairs.

## Dependencies
The header includes timex UAPI, compiler/types/param headers, and architecture `asm/timex.h`.

## Integration Points
NTP, adjtimex syscalls, clock adjustment, PPS, architecture cycle counters, and random entropy collection integrate here.

## Risks
Scaling constants affect clock convergence and stability. `random_get_entropy()` runs in hot interrupt paths and must stay low overhead. `shift_right()` handles negative values safely and should not be replaced by implementation-defined signed shifts.

## Test/Build Signals
Build architectures with and without `get_cycles()`. Runtime tests should validate adjtimex bounds, clock convergence behavior, PPS discipline, entropy fallback, and timer read support.
