# Research: sources/linux/tools/testing/selftests/arm64/bti/signal.h

## Purpose
This header declares the minimal signal helper API used by the freestanding BTI test.

## Important APIs/Data Structures
It includes Linux signal definitions and declares `sigemptyset()`, `sigaddset()`, `sigaction()`, and `sigprocmask()`.

## Control Flow
There is no runtime control flow.

## Dependencies
It depends on `linux/signal.h` and local `system.h` type definitions.

## Integration Points
`test.c` includes this header to install and manage SIGILL handling without libc.

## Risks
The declarations must match the local implementations in `signal.c` and the kernel ABI types.

## Test/Build Signals
Build failures indicate missing signal/kernel type definitions or mismatched freestanding prototypes.
