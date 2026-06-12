# Research: sources/llvm-project/libc/src/__support/CPP/functional.h

## Purpose
Implements a non-owning function reference wrapper for libc internals.

## Important APIs/Data Structures
Defines partial specialization `cpp::function<Ret(Params...)>` with callback thunk, nullable construction, templated callable binding, call operator, and bool conversion.

## Control Flow
Construction stores the callable address as `intptr_t` and installs a static callback thunk; invocation calls the thunk with forwarded parameters.

## Dependencies
Depends on stdint proxy, type traits, `forward`, and libc macros.

## Integration Points
Useful for passing callbacks without dynamic allocation or ownership.

## Risks
The wrapper does not own the callable; storing it beyond callable lifetime is unsafe. Default/null functions have no checked call path.

## Test/Build Signals
CMake target `functional`; tests should cover lambda/function binding, void/non-void returns, and null bool checks.
