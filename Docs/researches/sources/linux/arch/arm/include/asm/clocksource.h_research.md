# Research: sources/linux/arch/arm/include/asm/clocksource.h

## Purpose
Provides the ARM32 architecture shim for VDSO clocksource definitions.

## Important APIs/data structures
- Sole include of `asm/vdso/clocksource.h`.

## Control flow
No local logic; inclusion forwards consumers to the VDSO-facing clocksource definitions.

## Dependencies
Depends on the ARM VDSO clocksource header.

## Integration points
Used by ARM clocksource and VDSO timekeeping code that wants the architecture-specific clocksource contract through the standard `asm/clocksource.h` path.

## Risks
No local runtime logic; any risk is in the included VDSO header.

## Test/build signals
Signal is successful preprocessing and consistency with timekeeping/VDSO users.
