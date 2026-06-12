# Research: sources/llvm-project/compiler-rt/lib/xray/xray_arm.cpp

## Purpose

`xray_arm.cpp` implements runtime sled patching for 32-bit ARM XRay targets.

## Important APIs and Data Structures

It defines ARM `PatchOpcodes`, `patchFunctionEntry()`, `patchFunctionExit()`, `patchFunctionTailExit()`, `patchCustomEvent()`, `patchTypedEvent()`, `probeRequiredCPUFeatures()`, and `__xray_ArgLoggerEntry()`.

## Control Flow

Patch functions replace sled instruction sequences with branch or no-op encodings for enabling/disabling entry, exit, tail exit, custom event, and typed event instrumentation, then clear the instruction cache.

## Dependencies

It depends on ARM instruction encodings, XRay sled metadata, sanitizer common helpers, `__clear_cache`, and architecture-specific trampoline symbols.

## Integration Points

The generic XRay runtime dispatches to these patch functions for ARM binaries when instrumentation is toggled.

## Risks

ARM/Thumb state, instruction width, alignment, and branch reach are architecture-sensitive. Bad cache flushing or opcode selection can crash instrumented programs.

## Test and Build Signals

Build signals are ARM runtime compilation. Runtime signals include patch/unpatch tests and instrumented ARM functions reaching entry/exit/custom event trampolines correctly.
