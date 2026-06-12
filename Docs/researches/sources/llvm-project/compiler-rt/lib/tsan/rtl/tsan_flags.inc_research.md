# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_flags.inc

## Purpose
Defines the complete list of TSan-specific runtime flags using the `TSAN_FLAG` macro contract.

## Important APIs/Data Structures
Flags include annotation/reporting toggles, atomic behavior, memory flushing/profiling, history size, IO sync, suppressions, interceptor behavior, Apple log locking, and adaptive delay controls.

## Control Flow
The file has no standalone flow; it is included multiple times with different `TSAN_FLAG` definitions to generate fields, defaults, and parser registration.

## Dependencies
Depends on the includer defining `TSAN_FLAG` and on platform macros for conditional Apple flags.

## Integration Points
This is the single source of truth consumed by `tsan_flags.h` and `tsan_flags.cpp`.

## Risks
Changing defaults can affect large test surfaces. New flags must have types supported by the flag parser and remain valid in all inclusion contexts.

## Test/Build Signals
Build signal is successful macro expansion. Runtime signal is `TSAN_OPTIONS` accepting these names and help text listing them.
