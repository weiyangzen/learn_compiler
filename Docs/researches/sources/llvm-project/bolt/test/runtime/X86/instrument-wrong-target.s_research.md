# Research: sources/llvm-project/bolt/test/runtime/X86/instrument-wrong-target.s

## Purpose
This test checks that BOLT reports a clear error when runtime instrumentation attempts to link an instrumentation object for the wrong architecture.

## Important APIs and Data Structures
The assembly is AArch64 despite living in the X86 runtime directory, with symbols `_start`, `_init`, and `_fini`. A dummy `R_AARCH64_NONE` relocation forces the needed instrumentation path.

## Control Flow
The test assembles an AArch64 PIE, then runs `not llvm-bolt --instrument` and checks the architecture-mismatch diagnostic.

## Dependencies
It depends on AArch64 registered target support, lld, BOLT runtime instrumentation, and FileCheck.

## Integration Points
It integrates runtime instrumentation object selection with target architecture validation.

## Risks
Without this guard, BOLT could attempt to link x86_64 runtime code into an AArch64 context and fail obscurely or corrupt output.

## Test/Build Signals
Signals are the expected `BOLT-ERROR: linking object with arch x86_64 into context with arch aarch64` message.
