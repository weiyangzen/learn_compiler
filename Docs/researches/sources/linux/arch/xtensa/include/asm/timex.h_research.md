# Research: sources/linux/arch/xtensa/include/asm/timex.h

## Purpose
- Defines Xtensa's core timer selection and register-access helpers for Linux clocksource and timer interrupt setup.

## Important APIs/Data Structures
- `LINUX_TIMER` and `LINUX_TIMER_INT` selection logic based on which hardware compare timer is available below exception level.
- `ccount_freq`, `local_timer_setup()`, and inline register accessors `get_ccount()`, `set_ccount()`, `get_linux_timer()`, and `set_linux_timer()`.

## Control Flow
- Compile-time selection walks available timer interrupts and emits a build-time error if no suitable timer can be used by Linux.
- The inline helpers access Xtensa cycle-count and compare registers directly through SR instructions.

## Dependencies
- Depends on processor interrupt-level macros and `asm-generic/timex.h`.

## Integration Points
- Used by platform frequency calibration, timer IRQ setup, and generic timekeeping code on Xtensa.

## Risks
- Picking an unusable timer interrupt level would make the kernel boot but lose its fundamental scheduling clock.

## Test/Build Signals
- Build signal is either a valid timer selection or an intentional compile-time failure.
- Runtime signals are a stable tick source and sensible `ccount` frequency calibration.
