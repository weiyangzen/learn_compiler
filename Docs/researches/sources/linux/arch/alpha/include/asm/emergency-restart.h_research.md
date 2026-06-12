# Research: sources/linux/arch/alpha/include/asm/emergency-restart.h

## Purpose
This header provides the Alpha architecture include path for emergency restart support and currently defers entirely to the generic implementation.

## Important APIs/data structures
- Includes `asm-generic/emergency-restart.h`.

## Control flow
No runtime logic in this file.

## Dependencies
- Generic emergency-restart support.

## Integration points
- Keeps Alpha restart code aligned with the generic emergency restart API.

## Risks
- Minimal; architecture-specific restart quirks would need a local override if generic behavior becomes insufficient.

## Test/build signals
- Include resolution and successful restart-related builds are the relevant signals.
