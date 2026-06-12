# Research: sources/llvm-project/compiler-rt/lib/xray/xray_loongarch64.cpp

## Purpose

`xray_loongarch64.cpp` implements LoongArch64-specific XRay sled patching for function entry and exit instrumentation.

## Important APIs and Data Structures

The file defines LoongArch register numbers, encoders for `2RIx` and `1RI20` instruction formats, shared `patchSled()`, platform `patchFunctionEntry()`, `patchFunctionExit()`, `patchFunctionTailExit()`, and unimplemented custom/typed event patch hooks. It also supplies stubs for `__xray_ArgLoggerEntry()` and `__xray_FunctionTailExit()`.

## Control Flow

Enabling a sled writes stack save/restore, trampoline address materialization, function id materialization, and indirect call instructions after the first word. It then atomically replaces the first branch-over instruction with stack allocation. Disabling atomically restores the branch-over instruction. Tail exits currently use the normal exit trampoline.

## Dependencies

It depends on sanitizer common definitions, `xray_defs.h`, `xray_interface_internal.h`, and C++ atomics.

## Integration Points

Architecture-neutral patching in `xray_interface.cpp` calls these functions. Trampoline addresses come from the `XRayTrampolines` associated with the executable or DSO.

## Risks

The instruction encoders must match LoongArch64 immediate layouts, including split 64-bit trampoline addresses. No cache flush is visible in this file, so platform coherence assumptions matter. Argument, custom event, typed event, and distinct tail-exit support are incomplete.

## Test and Build Signals

Signals include LoongArch64 compiler-rt builds, patch/unpatch byte validation, runtime entry/exit tracing, DSO trampoline tests, and negative coverage showing custom/typed event patching remains unsupported.
