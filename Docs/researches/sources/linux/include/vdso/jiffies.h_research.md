# Research: sources/linux/include/vdso/jiffies.h

## Purpose
This header defines the vDSO-visible nanoseconds-per-tick constant.

## Important APIs/Data Structures
It defines `TICK_NSEC` as `(NSEC_PER_SEC + HZ / 2) / HZ`, rounded from the architecture/kernel `HZ` value.

## Control Flow
There is no control flow. Consumers use the constant for low-resolution time calculations.

## Dependencies
It includes `<asm/param.h>` for `HZ` and `<vdso/time64.h>` for `NSEC_PER_SEC`.

## Integration Points
It integrates with `vdso/ktime.h`, which defines low-resolution ktime constants from `TICK_NSEC`.

## Risks
The value must match kernel timekeeping assumptions for the configured `HZ`. Integer rounding is deliberate and should not be changed casually.

## Test/Build Signals
Signals include successful vDSO build across architectures and correct low-resolution clock behavior in timing tests.
