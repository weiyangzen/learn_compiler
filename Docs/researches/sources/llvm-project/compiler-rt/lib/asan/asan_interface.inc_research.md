# Research: sources/llvm-project/compiler-rt/lib/asan/asan_interface.inc

## Purpose
This include file lists ASan exported interface symbols for runtime exports, weak exports, and platform thunk generation.

## Important APIs/Data Structures
Entries use `INTERFACE_FUNCTION` and `INTERFACE_WEAK_FUNCTION`. The list covers initialization, reporting, shadow setters, load/store checks, fake stack APIs, memory intrinsics, poisoning APIs, global registration, sanitizer fiber helpers, pointer comparison/subtraction, unaligned access helpers, allocation-context updates, and weak option/suppression/error hooks.

## Control Flow
There is no standalone control flow. Consumers define the macros to build export tables, import thunks, or symbol lists.

## Dependencies
The symbols correspond to declarations in `asan_interface_internal.h`, public sanitizer interfaces, generated report functions, and platform-specific implementations.

## Integration Points
Compiler instrumentation, dynamic runtimes, sanitizer common interfaces, and Windows thunk code depend on this list staying synchronized with actual exported runtime symbols.

## Risks
Missing an exported function can break dynamic linking or instrumented code. Listing stale symbols can cause unresolved exports. Versioned mismatch symbols must match `asan_init_version.h`.

## Test/Build Signals
Shared-library export tests, Windows import thunk builds, and instrumented program link tests validate this file.
