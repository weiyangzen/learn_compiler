# Research: sources/linux/tools/testing/selftests/landlock/wait-pipe.c

## Purpose
Simple helper that notifies a parent over one pipe and waits for release on another.

## Important APIs/Data Structures
Uses argv-provided pipe fd numbers, `write`, `read`, and standard error reporting.

## Control Flow
The program expects exactly two fd arguments, writes one byte to the child-to-parent pipe, blocks reading one byte from the parent-to-child pipe, then exits successfully.

## Dependencies
Depends only on inherited pipe descriptors and libc/syscall behavior.

## Integration Points
Used by Landlock tests that need a child process to pause at a known point while the parent performs operations.

## Risks
Invalid fd arguments or closed pipes produce immediate failure. It does not validate that the bytes have semantic content.

## Test/Build Signals
Successful helper execution is a clean one-byte handshake and exit status `0`.
