# Research: sources/llvm-project/compiler-rt/lib/xray/xray_s390x.cpp

## Purpose

`xray_s390x.cpp` implements s390x-specific XRay sled patching for function entry and exit instrumentation.

## Important APIs and Data Structures

The file defines platform implementations of `patchFunctionEntry()`, `patchFunctionExit()`, `patchFunctionTailExit()`, `patchCustomEvent()`, and `patchTypedEvent()`, plus stubs for `__xray_ArgLoggerEntry()` and `__xray_FunctionTailExit()`.

## Control Flow

Enabling entry or exit writes the function id into the sled's `llilf` immediate and writes the pieces of the `stmg` instruction. Disabling entry writes a jump over the sled, while disabling exit restores a branch-register instruction. Tail exits use normal exit patching.

## Dependencies

It depends on sanitizer common definitions, `xray_defs.h`, `xray_interface_internal.h`, assertions, and C string headers.

## Integration Points

The architecture-neutral patching code in `xray_interface.cpp` calls these hooks. Comments indicate trampoline addresses are inserted at compile time rather than patched dynamically, which affects DSO support expectations.

## Risks

Instruction writes are direct stores without explicit cache maintenance in this file. The code comments mention `__xray_FunctionEntry` in the exit path, so tests should verify the compiler-generated sled/trampoline sequence. Custom and typed event sled patching is not implemented.

## Test and Build Signals

Signals include s390x builds, byte-level patch/unpatch tests, runtime entry/exit tracing, tail-exit-as-exit behavior, and unsupported custom/typed event behavior.
