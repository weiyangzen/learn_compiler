# Research: sources/llvm-project/compiler-rt/lib/msan/msan_flags.h

## Purpose
Defines the MSan runtime flag structure and accessor declaration.

## Important APIs/Data Structures
`struct Flags` expands fields from `msan_flags.inc` using the `MSAN_FLAG` macro and declares `SetDefaults()`. `Flags *flags()` returns the global MSan flags object.

## Control Flow
The header uses macro expansion to keep flag declarations synchronized with parser registration and default assignment in `msan.cpp`.

## Dependencies
Depends directly on `msan_flags.inc`. Types and defaults referenced in that include must be visible to files that include this header through their include order.

## Integration Points
`msan.cpp` defines `Flags::SetDefaults`, registers flags, parses defaults/environment, and exposes `flags()`. Allocator, poisoning, reporting, interceptors, and platform code read these flag fields to decide poisoning, reporting, signal wrapping, and statistics behavior.

## Risks
Adding a flag requires the macro entry to be compatible with all include contexts. Defaults that reference symbols, such as weak `__msan_keep_going`, require those symbols to be declared before expansion in implementation contexts.

## Test/Build Signals
Build failures catch malformed flag macro entries. Runtime signal is parsing through `MSAN_OPTIONS` and behavior changes in MSan tests.
