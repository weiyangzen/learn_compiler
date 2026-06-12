# Research: sources/llvm-project/libcxx/include/__new/launder.h

## Purpose

Implements `std::launder` and libc++ internal `__launder` wrapper around the compiler builtin for object lifetime aliasing rules.

## Important APIs/data structures

Defines `__launder<T>(T*)` and C++17 public `launder<T>(T*)`, both returning `__builtin_launder(p)` and marked nodiscard where applicable.

## Control flow

The function simply forwards the pointer to the builtin. Misuse diagnostics are intentionally delegated to the compiler builtin rather than duplicated with static assertions.

## Dependencies

Depends on libc++ configuration and compiler support for `__builtin_launder`.

## Integration points

Used by code that reconstructs objects in storage and needs a pointer that observes the new lifetime, and exposed through `<new>` as the standard API.

## Risks

Availability must match compiler support and C++17 standard mode. Any fallback that fails to model launder semantics could miscompile placement-new and union-lifetime code.

## Test/build signals

Build signals include C++17 launder tests, constexpr/noexcept checks, and compiler diagnostic tests for invalid uses.
