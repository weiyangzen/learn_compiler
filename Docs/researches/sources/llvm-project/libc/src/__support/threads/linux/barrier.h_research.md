# Research: sources/llvm-project/libc/src/__support/threads/linux/barrier.h

## Purpose
Declares the internal barrier representation used to fit inside public `pthread_barrier_t`.

## Important APIs/Data Structures
`Barrier` stores expected count, current waiting count, blocking phase flag, two `CndVar`s, and a `Mutex`. It declares static `init` and `destroy`, plus instance `wait`.

## Control Flow
The header only declares operations; implementation is in `barrier.cpp`. Static assertions enforce size/alignment compatibility with the public pthread type and expected sizes for `CndVar` and `Mutex`.

## Dependencies
Depends on pthread macros/types, `CndVar`, and `Mutex`.

## Integration Points
Used by public pthread barrier functions to reinterpret storage as `Barrier`.

## Risks
Any growth in `Barrier`, `CndVar`, or `Mutex` can violate public ABI storage constraints. Attribute support is not fully implemented in the implementation file.

## Test/Build Signals
Compile-time static assertions are key build signals. Runtime tests should exercise initialization, wait generations, and destroy behavior.
