# Research: sources/linux/arch/alpha/include/asm/delay.h

## Purpose
This header declares Alpha delay-loop primitives used for busy-wait timing.

## Important APIs/data structures
- `__delay(int loops)`: raw loop-count delay.
- `udelay(unsigned long usecs)`: microsecond delay.
- `ndelay(unsigned long nsecs)`: nanosecond delay, also re-exported by macro.

## Control flow
No logic is defined here; the header exposes architecture implementations elsewhere.

## Dependencies
- External Alpha timing/delay implementations.

## Integration points
- Used by generic and platform code needing calibrated busy waits on Alpha.

## Risks
- Busy-wait timing is calibration-sensitive; this header does not encode those guarantees itself.

## Test/build signals
- Validation is by successful linkage and correct timing behavior in hardware-specific delay users.
