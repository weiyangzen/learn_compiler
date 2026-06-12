# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_signals_standalone.h

## Purpose

`ubsan_signals_standalone.h` declares the standalone UBSan deadly-signal initialization hook.

## Important APIs and Data Structures

It declares `InitializeDeadlySignals()` in namespace `__ubsan`.

## Control Flow

Standalone runtime startup calls this declaration during common standalone initialization; the implementation either installs handlers or does nothing on unsupported targets.

## Dependencies

The header itself has minimal dependencies and is paired with sanitizer-common signal handling in the implementation.

## Integration Points

It is included by `ubsan_init.cpp` to keep signal setup isolated from the rest of initialization.

## Risks

The function must be safe to call during early startup and must maintain idempotence in the implementation.

## Test and Build Signals

Build signals are initializer code resolving the declaration. Runtime signals are signal handlers being installed once in standalone UBSan builds.
