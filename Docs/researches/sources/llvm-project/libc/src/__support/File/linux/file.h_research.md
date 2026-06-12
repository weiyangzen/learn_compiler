# Research: sources/llvm-project/libc/src/__support/File/linux/file.h

## Purpose
Declares the Linux `File` subclass and platform callback prototypes for Linux stdio support.

## Important APIs/Data Structures
The header declares callback functions `linux_file_write`, `linux_file_read`, `linux_file_seek`, and `linux_file_close`, and defines `LinuxFile`, which stores an integer file descriptor and passes Linux callbacks to the base `File` constructor. It also declares `create_file_from_fd`.

## Control Flow
There is no complex runtime flow in the header; construction binds callbacks and saves the fd.

## Dependencies
It depends on `off_t`, generic `File`, and config macros.

## Integration Points
Linux stdio setup and open functions construct `LinuxFile` instances, while generic `File` methods call back into the declared functions.

## Risks
All callbacks rely on `reinterpret_cast<LinuxFile *>` from `File *`, so only actual `LinuxFile` objects should use these callbacks. The fd lifetime is managed by `linux_file_close`.

## Test/Build Signals
Build coverage should confirm the subclass constructor remains constexpr-compatible with global streams. Runtime tests should validate fd retrieval and callback dispatch.
