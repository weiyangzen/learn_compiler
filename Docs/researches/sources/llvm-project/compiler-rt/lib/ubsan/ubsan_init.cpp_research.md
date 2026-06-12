# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_init.cpp

## Purpose

`ubsan_init.cpp` centralizes UBSan runtime initialization for standalone and plugin modes.

## Important APIs and Data Structures

Important functions are `InitAsStandalone()`, `InitAsStandaloneIfNecessary()`, `InitAsPlugin()`, internal `CommonInit()`, `CommonStandaloneInit()`, and `UbsanDie()`.

## Control Flow

Initialization is guarded by `ubsan_initialized` under `StaticSpinMutex`. Common setup initializes flags, suppressions, symbolizer integration, and coverage. Standalone mode additionally initializes sanitizer common, interceptors, signal handling, trap-loop detection, allocator/thread state, and die callback installation.

## Dependencies

It depends on UBSan flags/init headers, standalone signal/init hooks, sanitizer common runtime, coverage, suppressions, symbolizer, and platform guards.

## Integration Points

Constructors, preinit hooks, and sanitizer plugin entry paths call this before handlers run. `Die()` behavior is routed through the sanitizer common die callback.

## Risks

Initialization order is delicate, especially with preinit arrays and interceptors. Reentrant or concurrent initialization must be serialized. Plugin mode must avoid standalone-only setup that belongs to another sanitizer runtime.

## Test and Build Signals

Build signals are standalone/plugin UBSan targets linking. Runtime signals include single initialization under concurrent handler calls, parsed flags before first report, registered suppressions, installed signal handlers in standalone mode, and correct die callback behavior.
