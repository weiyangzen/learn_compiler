# Research: sources/gcc/libstdc++-v3/include/c_compatibility/signal.h

## Purpose
This file preserves the C header spelling `<signal.h>` for C++ sources.

## Important APIs/Data Structures
When `_GLIBCXX_NAMESPACE_C` is active, it re-exports `sig_atomic_t`, `raise`, and `signal` from `<csignal>`.

## Control Flow
The implementation is a simple include of `<csignal>` followed by a small `using` block.

## Dependencies
Its only direct dependency is `<csignal>`.

## Integration Points
It is used whenever code expects the C signal API under the C header name in a C++ translation unit.

## Risks
This header only remaps names. Async-signal-safety and host signal semantics are unchanged and remain platform-sensitive.

## Test/Build Signals
Compile tests should verify type and function visibility. Runtime behavior should be validated cautiously because signals are environment-dependent.
