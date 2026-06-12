# Research: sources/llvm-project/compiler-rt/lib/xray/xray_hexagon.cpp

## Purpose

`xray_hexagon.cpp` implements Hexagon-specific XRay sled patching for 32-bit targets.

## Important APIs and Data Structures

The file defines Hexagon opcode constants, packet parse bits, register numbers, instruction encoders for constant extenders and immediate transfers, `WriteInstFlushCache()`, shared `patchSled()`, and platform implementations of `patchFunctionEntry()`, `patchFunctionExit()`, `patchFunctionTailExit()`, `patchCustomEvent()`, and `patchTypedEvent()`.

## Control Flow

Enabling a function sled writes the call sequence after the first word, then atomically replaces the first jump with `allocframe(#0)` after cache maintenance. Disabling restores the first instruction to a jump over the sled. Custom and typed event sleds toggle the first word between a jump-over instruction and nop.

## Dependencies

It depends on sanitizer common definitions, `xray_defs.h`, `xray_interface_internal.h`, `<assert.h>`, and `<atomic>`. It also relies on Hexagon inline assembly for instruction and data cache synchronization.

## Integration Points

`xray_interface.cpp` calls these patch functions through architecture-neutral patching. Trampoline addresses come from `XRayTrampolines`. The file provides a stub `__xray_ArgLoggerEntry()` for linkage.

## Risks

Instruction encodings and packet parse bits must match the compiler-generated sled layout exactly. The first-word write is the concurrency boundary for executing threads. The custom and typed event functions return `false` even though they patch the first word, which affects higher-level success accounting.

## Test and Build Signals

Signals include Hexagon compiler-rt builds, patch/unpatch tests that inspect sled bytes, runtime entry/exit tracing, cache-coherency validation, and custom/typed event tests that account for the returned status.
