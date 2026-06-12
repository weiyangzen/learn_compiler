# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/aeabi_memmove.S

## Purpose
Implements ARM EABI memory move wrapper.

## Important APIs/Data Structures
Exports `__aeabi_memmove` plus aliases `__aeabi_memmove4` and `__aeabi_memmove8`.

## Control Flow
Delegates to libc `memmove`, tail-branching where possible and using a call/return sequence on Thumb1.

## Dependencies
Includes `../assembly.h`; depends on libc `memmove`.

## Integration Points
ABI shim for overlapping memory moves emitted by ARM codegen.

## Risks
Correctness depends on libc `memmove`; wrapper only adapts symbol and branch form.

## Test/Build Signals
Link and runtime tests should include overlapping ranges and alias resolution.
