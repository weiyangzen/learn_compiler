# Research: sources/linux/arch/um/os-Linux/file.c

## Purpose
- Wraps host Linux file, socket, pipe, mmap, eventfd, and poll syscalls behind UML OS abstraction helpers.

## Important APIs/Data Structures
- Relevant macros or build constants: `SHUT_RD`, `SHUT_WR`, `SHUT_RDWR`, `MAX_RCV_FDS`.

## Control Flow
- Most functions are one-for-one wrappers that translate host errno and flags into UML's `os_*` API, but socket helpers also manage ancillary-fd passing and local Unix-socket setup.
- The mmap helpers return shared writable mappings for the time-travel shared-memory protocol and related host-side consumers.

## Dependencies
- Direct includes reference: `<stdio.h>`, `<unistd.h>`, `<stdlib.h>`, `<string.h>`, `<errno.h>`, `<fcntl.h>`, `<signal.h>`, `<linux/falloc.h>`, ....
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- Provides the common host I/O substrate reused by memory, time-travel, console, and helper-management code.

## Risks
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.
- Address-space synchronization bugs can leak stale mappings or turn host errors into guest memory corruption.

## Test/Build Signals
- The file is 726 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
