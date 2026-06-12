# Research: sources/linux/arch/powerpc/include/asm/delay.h

## Purpose
Declares delay primitives and provides a PowerPC-specific timed polling macro based on the timebase.

## Important APIs/data structures
Exports `__delay()`, `udelay()`, PPC64-only `mdelay(n)` as `udelay(n * 1000)`, and the `spin_event_timeout(condition, timeout, delay)` macro.

## Control flow
`spin_event_timeout` measures elapsed time with `mftb()` and `tb_ticks_since()`. If a nonzero inter-poll delay is requested, it loops with `udelay(delay)`; otherwise it enters a CPU-relax spinning section with `spin_begin()`, `spin_cpu_relax()`, and `spin_end()`. On timeout it performs one final condition read before returning.

## Dependencies
Depends on `linux/processor.h` and `asm/time.h`, plus PPC64 config for the `mdelay` override.

## Integration points
Used by hardware polling code that needs microsecond-granularity timeouts and by generic callers of delay primitives.

## Risks
Busy-wait loops can be expensive and assume timebase progress. The PPC64 `mdelay` override intentionally trades overflow safety for more accurate behavior on shared-processor systems.

## Test/build signals
Build signals are broad inclusion in driver and arch code. Runtime confidence comes from hardware initialization paths that poll status bits without hanging or timing out incorrectly.
