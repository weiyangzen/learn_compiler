# Research: sources/linux/tools/testing/selftests/arm64/fp/asm-offsets.h

## Purpose
This generated-style header provides signal and ucontext offsets/constants for arm64 FP assembly tests.

## Important APIs/Data Structures
It defines sizes and offsets such as `sa_sz`, `sa_flags`, `sa_handler`, `sa_mask_sz`, signal numbers, `SA_NODEFER`, `SA_SIGINFO`, and `ucontext_regs`.

## Control Flow
There is no runtime flow; assembly sources include the constants for structure access and signal setup.

## Dependencies
The constants must match the arm64 Linux UAPI structure layout used by the assembly tests.

## Integration Points
FP assembly tests can include this file to avoid hard-coding offsets repeatedly.

## Risks
If kernel UAPI or userspace ABI layout changes, stale constants can make signal handlers or context parsing corrupt memory.

## Test/Build Signals
Runtime signal-handling failures in FP assembly tests can point to incorrect offsets here.
