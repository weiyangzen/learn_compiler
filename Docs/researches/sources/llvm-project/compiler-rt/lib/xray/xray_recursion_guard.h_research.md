# Research: sources/llvm-project/compiler-rt/lib/xray/xray_recursion_guard.h

## Purpose

`xray_recursion_guard.h` defines a small RAII guard that prevents recursive entry into XRay handlers, especially from signal handlers or instrumented runtime paths.

## Important APIs and Data Structures

`RecursionGuard` stores a reference to a thread-local `atomic_uint8_t` and a `Valid` flag. Its constructor atomically exchanges the running flag to one, `operator bool()` reports whether acquisition succeeded, and the destructor clears the flag only when acquired.

## Control Flow

Handler code constructs a guard, immediately returns if it is invalid, and otherwise proceeds. On scope exit, the destructor releases the guard.

## Dependencies

It depends only on sanitizer atomics.

## Integration Points

FDR logging uses it around handler logic. Profiling uses separate guards for event handling and thread-local initialization/cleanup. The guard supports the broader `XRAY_NEVER_INSTRUMENT` strategy by handling runtime reentrancy that attributes alone cannot prevent.

## Risks

The guard is non-recursive and per atomic flag. Using a shared flag across unrelated paths can suppress legitimate work; using distinct flags for the same critical path can fail to prevent recursion. The destructor must run, so placement in no-exception hot paths is important.

## Test and Build Signals

Signals include handler tests that trigger nested instrumentation or signal delivery, profiling/FDR recursion suppression, and simple unit coverage that failed acquisition leaves the flag owned by the outer guard until destruction.
