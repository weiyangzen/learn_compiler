# Research: sources/gcc/libiberty/vfork.c

## Purpose
Provides a trivial `vfork` emulation by delegating to plain `fork` on systems without a real `vfork`.

## Important APIs/Data Structures
Sole API: `int vfork (void)`.

## Control Flow
The body simply returns `fork()`.

## Dependencies
Includes `ansidecl.h` and references external `fork`.

## Integration Points
This shim lets callers compile against `vfork` without scattering host conditionals through the codebase.

## Risks
It deliberately does not reproduce the exact address-space and scheduling semantics of a true `vfork`, so any caller depending on those subtleties is only getting API compatibility, not behavioral identity.

## Test/Build Signals
No tests or build rules are present. The file is intentionally a one-line compatibility layer.
