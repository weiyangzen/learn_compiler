# Research: sources/linux/arch/powerpc/include/asm/emergency-restart.h

## Purpose
Provides the PowerPC include alias for the generic emergency restart interface.

## Important APIs/data structures
It exports the contents of `asm-generic/emergency-restart.h` without adding PowerPC-specific declarations.

## Control flow
No local logic exists; inclusion resolves directly to the generic restart helpers.

## Dependencies
Depends entirely on `asm-generic/emergency-restart.h`.

## Integration points
Used by architecture code that includes the standard `asm/emergency-restart.h` path.

## Risks
There is no local risk beyond tracking the generic interface.

## Test/build signals
Successful inclusion by restart and panic paths is the main signal.
