# Research: sources/linux/include/linux/cmpxchg-emu.h

## Purpose
This header provides a wrapper include for architectures or code paths that use emulated compare-exchange support.

## Important APIs/Data Structures
The file contains only an include guard and includes `asm/cmpxchg-emu.h`. It defines no public structures or functions itself.

## Control Flow
Including code receives architecture-provided cmpxchg emulation declarations or definitions from the asm header.

## Dependencies
The only dependency is `asm/cmpxchg-emu.h`, which must be supplied by the architecture.

## Integration Points
It is a generic Linux include path that routes portable code to architecture-specific compare-exchange emulation.

## Risks
Because this header adds no fallback, unsupported architectures must provide the asm header or avoid including it. Correctness depends entirely on the architecture implementation.

## Test/Build Signals
Build signal is successful inclusion and symbol/macro availability from `asm/cmpxchg-emu.h`. Runtime signal would be correct atomic compare-exchange behavior in users of that emulation.
