# Research: sources/linux/arch/openrisc/lib/delay.c

## Purpose
Implements busy-wait delay loops for OpenRISC using the current hardware timer when available.

## Important APIs/Data Structures
- functions: `read_current_timer`, `__delay`, `__const_udelay`, `__udelay`, `__ndelay`
- declarations: `EXPORT_SYMBOL`

## Control Flow
Delay helpers derive loop counts or timer deltas from the current timer source, then busy-wait until the requested interval has elapsed.

## Dependencies
- Direct includes: `linux/kernel.h`, `linux/export.h`, `linux/init.h`, `linux/timex.h`, `asm/param.h`, `asm/delay.h`, `asm/timex.h`, `asm/processor.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `read_current_timer`, `__delay`, `__const_udelay`, `__udelay`, `__ndelay`.
- Provides low-level primitives that generic kernel code or modules call through exported symbols or architecture overrides.

## Risks
The main risks are architecture-specific drift and weak test coverage: low-level code here often compiles cleanly even when register assumptions, memory ordering, or ABI details are wrong.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements.
