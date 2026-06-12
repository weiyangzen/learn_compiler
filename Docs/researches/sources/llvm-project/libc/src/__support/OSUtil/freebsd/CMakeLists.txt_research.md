# Research: sources/llvm-project/libc/src/__support/OSUtil/freebsd/CMakeLists.txt

## Purpose
Defines FreeBSD OS utility targets and includes architecture-specific syscall wrappers.

## Important APIs/Data Structures
The build adds the architecture subdirectory, `syscall_wrappers`, and creates `freebsd_util` from `exit.cpp` and `io.h`.

## Control Flow
CMake returns if the architecture subdirectory is absent, adds needed subdirectories, and declares the utility object library with dependencies on architecture syscall support and write wrapper.

## Dependencies
Dependencies include the selected architecture utility, FreeBSD write syscall wrapper, and config macros.

## Integration Points
The parent OSUtil CMake aliases `freebsd_util` as `osutil` for FreeBSD targets.

## Risks
Target naming must match architecture-specific CMake output. Only architectures with subdirectories are supported.

## Test/Build Signals
FreeBSD builds should confirm wrapper targets and `freebsd_util` are present for x86_64 and other supported architectures.
