# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stoptheworld.h

## Purpose
This header defines the sanitizer stop-the-world interface used to suspend all other threads and inspect their register state. It is a cross-platform contract for leak checking and other whole-process analyses.

## Important APIs/Data Structures
`SuspendedThreadsList` is the main abstraction, exposing `GetRegistersAndSP`, `ThreadCount`, and `GetThreadID`. `PtraceRegistersStatus` reports whether register capture succeeded, and `StopTheWorld` plus `StopTheWorldCallback` define the public execution API.

## Control Flow
Callers invoke `StopTheWorld` with a callback and opaque argument. Platform backends suspend threads, instantiate a backend-specific `SuspendedThreadsList`, run the callback in a constrained environment, then resume threads before returning.

## Dependencies
It depends on common sanitizer types, vectors, and thread identifiers, but the actual suspension/register logic is delegated to per-platform `.cpp` files.

## Integration Points
LeakSanitizer-style code uses this interface to enumerate thread stacks safely. Platform backends for Linux, NetBSD, macOS, Windows, and Fuchsia all implement the same callback contract.

## Risks
The header explicitly forbids using libc inside the callback and forbids calling `exit`, which means misuse can deadlock or corrupt process state. Because the base class uses `UNIMPLEMENTED()` rather than pure virtuals, wrong instantiation fails at runtime.

## Test/Build Signals
Build success requires at least one platform backend to define `StopTheWorld`. Runtime tests should verify thread counts, register capture status handling, and that callbacks can safely inspect suspended threads.
