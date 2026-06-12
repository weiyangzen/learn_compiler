# Research: sources/llvm-project/compiler-rt/lib/xray/xray_AArch64.cpp

## Purpose

`xray_AArch64.cpp` implements runtime patching of XRay sleds for AArch64 targets.

## Important APIs and Data Structures

It defines AArch64 `PatchOpcodes`, `patchFunctionEntry()`, `patchFunctionExit()`, `patchFunctionTailExit()`, `patchCustomEvent()`, `patchTypedEvent()`, `probeRequiredCPUFeatures()`, and uses `__clear_cache()`.

## Control Flow

Patch functions compute the target sled address, write branch/nop instruction sequences for enable or disable operations, and flush the instruction cache over the modified range so executing threads see updated code.

## Dependencies

It depends on XRay interface/internal sled definitions, AArch64 instruction encodings, sanitizer common utilities, and the platform cache-flush intrinsic.

## Integration Points

The generic XRay runtime calls these functions when enabling/disabling instrumentation points on AArch64 binaries.

## Risks

Instruction encodings, branch reach, alignment, and cache flushing must be exact. Incorrect patching can corrupt executable code or leave stale instructions executing.

## Test and Build Signals

Build signals are AArch64 runtime compilation. Runtime signals include successful `__xray_patch()`/unpatch cycles, function entry/exit/custom/typed event logging, and no illegal-instruction crashes.
