# Research: sources/linux/tools/testing/selftests/arm64/bti/system.h

## Purpose
This header defines the minimal freestanding system interface for BTI test sources.

## Important APIs/Data Structures
It defines `size_t` and `ssize_t` from kernel types, includes Linux compiler/errno and arm64 hwcap/ptrace/unistd headers, and declares `syscall()`, `exit()`, and `write()`.

## Control Flow
There is no runtime flow.

## Dependencies
It depends on Linux UAPI headers and local implementations in `syscall.S` and `system.c`.

## Integration Points
All C sources in the BTI freestanding runtime include this header instead of libc system headers.

## Risks
The minimal type set is enough for current tests but not a general libc replacement. Type mismatches with kernel UAPI headers would affect syscall wrappers and signal code.

## Test/Build Signals
Compilation of the freestanding BTI objects validates that all required types and prototypes are present.
