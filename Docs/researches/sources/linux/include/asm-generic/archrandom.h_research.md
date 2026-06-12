# Research: sources/linux/include/asm-generic/archrandom.h

## Purpose
Provides generic fallback architecture-random interfaces for platforms without hardware random instructions.

## Important APIs/Data Structures
Defines `arch_get_random_longs()` and `arch_get_random_seed_longs()` as inline functions returning zero, indicating no random longs were produced.

## Control Flow
Both functions ignore their output buffer and maximum count and immediately return `0`.

## Dependencies
Relies on `size_t` and `__must_check` from surrounding kernel headers.

## Integration Points
Used by the kernel random subsystem as the architecture hook when no stronger architecture implementation exists.

## Risks
Callers must treat zero as no entropy available. This header must not be mistaken for a software RNG; it is only an absence-of-hardware fallback.

## Test/Build Signals
Build signal is successful random subsystem compilation on generic architectures. Runtime signal is that entropy initialization falls back to non-arch sources when these helpers return zero.
