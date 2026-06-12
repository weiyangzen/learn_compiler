# Research: sources/linux/arch/loongarch/lib/delay.c

## Purpose
This file implements the busy-wait delay primitives for LoongArch: raw cycle delay plus microsecond and nanosecond wrappers.

## Important APIs/Data Structures
The exported APIs are `__delay()`, `__udelay()`, and `__ndelay()`. The code uses `get_cycles()`, `cpu_relax()`, `HZ`, and `lpj_fine`.

## Control Flow
`__delay()` snapshots the current cycle counter and spins until the requested delta has elapsed. `__udelay()` and `__ndelay()` convert time units into cycle counts via multiplication constants and feed the result into `__delay()`.

## Dependencies
It depends on the cycle counter, `lpj_fine` calibration, and generic delay infrastructure headers.

## Integration Points
These are architecture-standard delay hooks used throughout the kernel for short busy waits and by code that cannot sleep.

## Risks
Accuracy depends on calibration and stable cycle-counter semantics. The comments explicitly note that these wrappers are intended only for very short delays, so misuse at larger scales wastes CPU and may be inaccurate.

## Test/Build Signals
The functions are exported, so link success for callers is the build signal. Runtime validation is approximate delay accuracy and lack of regressions in hardware poll loops.
