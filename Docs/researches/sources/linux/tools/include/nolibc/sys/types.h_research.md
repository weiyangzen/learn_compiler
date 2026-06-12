# Research: sources/linux/tools/include/nolibc/sys/types.h

## Purpose

`sys/types.h` is a nolibc compatibility shim that exposes the main nolibc type definitions under the traditional system header path.

## Important APIs and Data Structures

The API surface is inherited from `../types.h`, including `struct timespec`, `struct timeval`, `struct stat`, `struct linux_dirent64`, syscall-related typedefs, wait macros, and `container_of()`.

## Control Flow

There is no runtime flow. Including this file forwards to `types.h`.

## Dependencies

The only direct dependency is `../types.h`.

## Integration Points

It supports code that includes `<sys/types.h>` while using the nolibc include directory, and it is also included by the nolibc umbrella.

## Risks

Completeness is limited to the types nolibc defines. Programs requiring broader libc or POSIX type coverage may need additional headers.

## Test and Build Signals

Signals include direct inclusion builds and compile tests for common typedefs and structures through both `types.h` and `sys/types.h`.
