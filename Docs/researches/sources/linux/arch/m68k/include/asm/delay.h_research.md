# Research: sources/linux/arch/m68k/include/asm/delay.h

## Purpose
This header implements busy-wait delay primitives for m68k using `loops_per_jiffy` and CPU-specific arithmetic/alignment choices.

## Important APIs/Data Structures
The key APIs are `__delay`, `__udelay`, `udelay`, and `ndelay`, plus the helper `__xdelay` on CPUs with 64-bit multiply support and `__bad_udelay` for oversized constant delays. Important constants/macros include `DELAY_ALIGN` and `HZSCALE`.

## Control Flow
`__delay()` runs a tight subtract-and-branch loop in asm. Above that, compile-time CPU feature tests choose between an approximate scaled multiplication path for CPUs without `32x32->64` multiply and a `mulul`-based path otherwise. `udelay(n)` also branches at compile time on whether `n` is constant, optionally calling `__bad_udelay()` for obviously invalid large values.

## Dependencies
It depends on `asm/param.h`, `HZ`, `loops_per_jiffy`, `DIV_ROUND_UP`, and CPU feature Kconfig such as `CONFIG_COLDFIRE` and `CONFIG_CPU_HAS_NO_MULDIV64`.

## Integration Points
These delays are used by low-level drivers and platform code that need short timing waits during hardware programming.

## Risks
Busy-wait accuracy depends on correct calibration of `loops_per_jiffy` and valid clock assumptions. The approximate path for simpler CPUs is intentionally coarse, so misuse for larger delays or precise timing can be problematic.

## Test/Build Signals
Signals include successful compilation across CPU variants and sane timing behavior for small hardware delays during driver bring-up.
