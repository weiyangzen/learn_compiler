# Research: sources/llvm-project/compiler-rt/lib/xray/xray_mips64.cpp

## Purpose

`xray_mips64.cpp` implements MIPS64-specific XRay sled patching for function entry and exit instrumentation.

## Important APIs and Data Structures

The file defines 64-bit MIPS opcode constants, register numbers, instruction encoders, shared `patchSled()`, platform `patchFunctionEntry()`, `patchFunctionExit()`, `patchFunctionTailExit()`, unimplemented custom/typed event hooks, and trampoline stubs.

## Control Flow

Enabling writes a 64-bit call sequence after the first sled word: save `ra` and `t9`, materialize the tracing hook across four 16-bit chunks, materialize the function id, call `jalr`, restore registers, and deallocate the stack frame. It atomically writes the initial stack allocation last. Disabling restores a branch over the 60-byte sled.

## Dependencies

It depends on sanitizer common definitions, `xray_defs.h`, `xray_interface_internal.h`, and C++ atomics.

## Integration Points

The generic patching API delegates MIPS64 sled rewriting here. Trampoline selection comes from the registered `XRaySledMap` for the object being patched.

## Risks

Address materialization must preserve all 64 bits in the correct order. Delay-slot behavior is part of the call sequence. Tail exits are not distinguished from exits, and custom/typed event sleds are not implemented.

## Test and Build Signals

Signals include MIPS64 builds, runtime patch/unpatch tests, byte-level sled validation, function id high/low coverage, DSO trampoline tests, and unsupported custom/typed event behavior.
