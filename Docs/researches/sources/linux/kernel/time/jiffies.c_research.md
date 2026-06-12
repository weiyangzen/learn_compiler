# Research: sources/linux/kernel/time/jiffies.c

## Purpose
`jiffies.c` provides the fallback jiffies-based clocksource and sysctl conversion helpers for values expressed in seconds, USER_HZ ticks, or milliseconds. The jiffies clocksource is the lowest-rated baseline clocksource intended to work on all systems.

## Important APIs/Data Structures
The static `clocksource_jiffies` reads the global `jiffies` counter, has rating `1`, a 32-bit mask, and coarse `TICK_NSEC << JIFFIES_SHIFT` scaling. `jiffies_lock` and `jiffies_seq` protect `jiffies_64` reads on 32-bit systems. Exported APIs include `get_jiffies_64()` on 32-bit, exported `jiffies`, `register_refined_jiffies()`, `proc_dointvec_jiffies()`, `proc_dointvec_userhz_jiffies()`, `proc_dointvec_ms_jiffies()`, and `proc_doulongvec_ms_jiffies_minmax()`.

## Control Flow
`init_jiffies_clocksource()` registers the base jiffies clocksource at core init. `clocksource_default_clock()` weakly returns this source unless an architecture overrides it. `register_refined_jiffies()` clones the base clocksource, improves its name/rating, computes a more accurate multiplier from an external cycles-per-second value, and registers it.

With `CONFIG_PROC_SYSCTL`, helper functions convert sysctl integers to and from kernel jiffies using HZ, USER_HZ clock ticks, or milliseconds. Public proc handlers pass those converters into generic proc integer/minmax conversion helpers. Without proc sysctl support, internal converter functions return `-ENOSYS`.

## Dependencies
The file depends on clocksource registration, jiffies definitions, module exports, initcalls, proc sysctl conversion helpers, and `tick-internal.h`/`timekeeping.h`.

## Integration Points
Timekeeping always has a minimal clocksource available through this file. Architectures may override `clocksource_default_clock()`. Kernel sysctl tables use the exported proc handlers to present user-friendly time units while storing kernel values in jiffies.

## Risks
The jiffies clocksource is coarse and can be inaccurate on tickless systems or when timer interrupts are missed. 32-bit `jiffies_64` reads require seqcount protection. Conversion helpers must preserve min/max semantics and unit expectations; mistakes change sysctl ABI behavior.

## Test/Build Signals
Build behavior differs for 32-bit versus 64-bit and with `CONFIG_PROC_SYSCTL`. Runtime signals include successful core registration of `jiffies`, possible registration of `refined-jiffies`, correct `/proc/sys` unit conversion, and stable fallback timekeeping when no better clocksource is available.
