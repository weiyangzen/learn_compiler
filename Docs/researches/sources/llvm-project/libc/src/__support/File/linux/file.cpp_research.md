# Research: sources/llvm-project/libc/src/__support/File/linux/file.cpp

## Purpose
Implements the Linux specialization of `File` using direct `read`, `write`, `lseek`, `close`, `open/openat`, and `fcntl` operations.

## Important APIs/Data Structures
Definitions include `linux_file_write`, `linux_file_read`, `linux_file_seek`, `linux_file_close`, `openfile`, `create_file_from_fd`, and `get_fileno`. The platform type is `LinuxFile`.

## Control Flow
Read/write/seek callbacks reinterpret the generic `File` as `LinuxFile` and call syscalls. `openfile` parses mode flags, maps them to Linux open flags, opens with 0666 creation mode, allocates a default buffer and `LinuxFile`, and adds it to the global file list. `create_file_from_fd` validates mode against fd access flags, enables append mode when requested, allocates the wrapper, and seeks to end if needed.

## Dependencies
It depends on stdio/off_t/fcntl macros, generic File support, OSUtil fcntl and lseek wrappers, syscall support, allocation checking, libc errno, sys/stat flags, and syscall numbers.

## Integration Points
This file supplies the Linux `platform_file` library used by stdio functions and `File::openfile`.

## Risks
If allocation of `LinuxFile` fails after buffer allocation, the buffer is not released in this file. `openfile` parses exclusive mode `'x'` but does not add `O_EXCL` to `open_flags`. Access validation in `create_file_from_fd` handles read-only and write-only but relies on update-mode flag semantics for `O_RDWR`. Append conversion mutates fd flags with `F_SETFL`.

## Test/Build Signals
Tests should cover all mode strings, invalid modes, append behavior, fd access mismatch, open failure, allocation failure paths, `fileno`, close removing from list, and syscall error propagation.
