# Research: sources/llvm-project/libc/src/__support/File/linux/CMakeLists.txt

## Purpose
Defines Linux-specific object libraries for the generic File and Dir abstractions.

## Important APIs/Data Structures
The build file creates `file` from `file.cpp`/`file.h` and `linux_dir` from `dir.cpp`, with dependencies on fcntl/stdio macros, syscall headers, OSUtil, lseek wrapper, `ErrorOr`, generic File/Dir targets, and errno.

## Control Flow
CMake unconditionally declares the two Linux object libraries when the Linux subdirectory is selected by the parent.

## Dependencies
Dependencies include syscall numbers, sys/stat, OSUtil syscall wrappers, generic `File.file` and `File.dir`, allocation support, and errno.

## Integration Points
The parent File CMake aliases `libc.src.__support.File.linux.file` as `platform_file` and `linux_dir` as `platform_dir`.

## Risks
Target names must match the parent alias construction. A TODO notes migration to proxy headers remains incomplete.

## Test/Build Signals
Linux builds should confirm both object libraries are created and linked into stdio/dirent tests. Syscall wrapper dependencies must be available for lseek and open/read/write/close use.
