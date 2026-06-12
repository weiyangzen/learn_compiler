# Research: sources/linux/arch/x86/purgatory/stack.S

## Purpose
This file contributes a dedicated stack object for the loaded kernel transition path used by purgatory/entry code.

## Important APIs/Data Structures
- Global symbol `stack` with trailing `stack_end` labels a 4096-byte aligned reserved area in `.data`.

## Control Flow
- There is no executable logic; it only reserves stack storage.

## Dependencies
- Consumed by the assembly entry code that needs a prepopulated safe stack.

## Integration Points
- Part of the standalone purgatory image layout.

## Risks
- Stack size is fixed and intentionally small; consumers must keep early transition logic minimal.

## Test/Build Signals
- Build presence in the purgatory object list is the main signal.
