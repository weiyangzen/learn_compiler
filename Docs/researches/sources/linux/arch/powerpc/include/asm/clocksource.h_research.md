# Research: sources/linux/arch/powerpc/include/asm/clocksource.h

## Purpose
Acts as the PowerPC arch wrapper for VDSO clocksource definitions.

## Important APIs/data structures
It exports whatever `asm/vdso/clocksource.h` provides and adds no new local types or functions.

## Control flow
There is no local control flow. Inclusion redirects users to the VDSO-facing clocksource contract.

## Dependencies
Directly depends on `asm/vdso/clocksource.h`.

## Integration points
Used by arch and VDSO code that wants a stable PowerPC include path for clocksource declarations.

## Risks
Because it is only a wrapper, any API drift or semantic change happens in the included VDSO header rather than here.

## Test/build signals
Build success is the primary signal: code including `asm/clocksource.h` must resolve through to the VDSO clocksource declarations cleanly.
