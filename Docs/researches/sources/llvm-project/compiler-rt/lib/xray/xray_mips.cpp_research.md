# Research: sources/llvm-project/compiler-rt/lib/xray/xray_mips.cpp

## Purpose

`xray_mips.cpp` implements 32-bit MIPS XRay sled patching for function entry and exit instrumentation.

## Important APIs and Data Structures

The file defines MIPS opcodes, register numbers, regular and special instruction encoders, shared `patchSled()`, platform entry/exit/tail patch functions, unimplemented custom/typed event patch hooks, and stubs for arg logging and tail-exit trampolines.

## Control Flow

Enabling a sled writes save/restore instructions, constructs the tracing hook address in `t9`, constructs the function id in `t0`, calls through `jalr`, and writes the stack-frame creation instruction last with a release atomic store. Disabling restores the first instruction to a branch over the 44-byte sled. Tail exits are patched as normal exits.

## Dependencies

It depends on sanitizer common definitions, XRay internal patching declarations, `xray_defs.h`, and C++ atomics.

## Integration Points

`xray_interface.cpp` makes code pages writable and calls these patch hooks for MIPS sled entries. Trampolines are provided through `XRayTrampolines`.

## Risks

The patch relies on MIPS delay-slot behavior and `t9`/global-offset-table conventions. The comments note uncertainty for static relocation. Custom and typed events are unsupported. The first instruction is the concurrency boundary and must be written last.

## Test and Build Signals

Signals include MIPS compiler-rt builds, sled byte patch/unpatch tests, runtime tracing on PIC and static-style configurations, branch-distance validation, and tests confirming custom/typed events fail gracefully.
