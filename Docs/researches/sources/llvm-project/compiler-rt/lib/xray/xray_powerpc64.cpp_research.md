# Research: sources/llvm-project/compiler-rt/lib/xray/xray_powerpc64.cpp

## Purpose

`xray_powerpc64.cpp` implements little-endian PowerPC64 XRay sled patching and minimal CPU feature probing for runtime instrumentation.

## Important APIs and Data Structures

It defines `JumpOverInstNum`, a local `clearCache()` helper using `dcbf`, `sync`, `icbi`, and `isync`, platform patch functions for entry, exit, tail exit, custom event, and typed event, plus `probeRequiredCPUFeatures()` and trampoline stubs.

## Control Flow

Entry and exit enabling writes two instructions that load the function id. Disabling entry writes a branch over the sled. Disabling exit restores the branch/return instruction stored after the jump-over region. After each write, `clearCache()` flushes the affected bytes. Tail exits reuse exit patching.

## Dependencies

It depends on sanitizer common definitions, `xray_defs.h`, internal XRay interface declarations, `xray_utils.h`, atomics, assertions, and string utilities. The file rejects big-endian PowerPC64 at compile time.

## Integration Points

`xray_interface.cpp` delegates PowerPC64 patching here. Some trampoline calls are statically inserted by sled generation, which is why DSO trampoline support is marked TODO.

## Risks

Big-endian is unsupported. Trampoline addresses are not written during patching, limiting DSO instrumentation completeness. Custom and typed event patching are unimplemented. Cache flush correctness is required for modified instruction visibility.

## Test and Build Signals

Signals include little-endian PowerPC64 builds, compile-time rejection on unsupported endian configurations, sled patch/unpatch tests, entry/exit runtime traces, cache coherency tests, and unsupported event patch tests.
