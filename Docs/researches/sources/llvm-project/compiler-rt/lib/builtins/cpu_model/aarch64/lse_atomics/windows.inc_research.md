# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/aarch64/lse_atomics/windows.inc

## Purpose
Implements Windows AArch64 LSE atomics detection.

## Important APIs/Data Structures
Uses Windows processor feature constants such as `PF_ARM_V81_ATOMIC_INSTRUCTIONS_AVAILABLE` and writes `__aarch64_have_lse_atomics`.

## Control Flow
The fragment calls the Windows processor-feature API and stores true when the OS reports ARMv8.1 atomic instruction availability.

## Dependencies
Depends on `windows.h` and `processthreadsapi.h`.

## Integration Points
Included by `aarch64.c` for `_WIN32` AArch64 targets and consumed by out-of-line atomics runtime code.

## Risks
SDKs may lack the ARM atomic feature constant, so local definitions must match Windows. False positives cause illegal instructions.

## Test/Build Signals
Build with multiple Windows SDK versions and run on ARM64 Windows systems with known atomics support.
