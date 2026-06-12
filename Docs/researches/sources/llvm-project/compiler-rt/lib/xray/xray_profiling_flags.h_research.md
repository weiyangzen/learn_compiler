# Research: sources/llvm-project/compiler-rt/lib/xray/xray_profiling_flags.h

## Purpose

`xray_profiling_flags.h` declares the profiling mode flag container and accessors.

## Important APIs and Data Structures

`struct ProfilerFlags` is generated from `xray_profiling_flags.inc`. The header declares global storage `xray_profiling_flags_dont_use_directly`, the inline `profilingFlags()` accessor, `ProfilerFlags::setDefaults()`, and `registerProfilerFlags()`.

## Control Flow

There is no standalone runtime flow. Profiling initialization populates the global flags, and profiling/collector code reads them during buffer queue setup, serialization, and flushing.

## Dependencies

It depends on sanitizer flag parser/internal definitions and the `.inc` macro list.

## Integration Points

`xray_profiling.cpp`, `xray_profile_collector.cpp`, and `xray_function_call_trie.h` use this header for allocator and grace-period configuration.

## Risks

The global mutable flags object must be initialized before dependent code reads size limits. Since allocator sizes are used for fixed arenas, invalid or too-small values can cause profiling data loss.

## Test and Build Signals

Signals include successful macro expansion, parser registration for all profiling fields, profiling initialization with default and custom options, and tests that allocator-size flags affect collection capacity.
