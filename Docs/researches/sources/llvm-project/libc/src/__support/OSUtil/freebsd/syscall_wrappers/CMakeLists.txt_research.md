# Research: sources/llvm-project/libc/src/__support/OSUtil/freebsd/syscall_wrappers/CMakeLists.txt

## Purpose
Declares header-library targets for FreeBSD syscall wrappers.

## Important APIs/Data Structures
Targets include `close`, `getrandom`, `mmap`, `mprotect`, `munmap`, `open`, `read`, and `write`.

## Control Flow
CMake adds each wrapper as an independent header library with common, error, config, syscall-number, and type dependencies as needed.

## Dependencies
Dependencies include `ErrorOr`, common/config support, syscall numbers, and type headers such as `ssize_t`, `off_t`, `mode_t`, and `size_t`.

## Integration Points
FreeBSD OSUtil, allocation, I/O, and randomness code use these wrappers to avoid duplicating syscall error conversion.

## Risks
The wrappers are header-only and rely on `freebsd/syscall.h` architecture support. Missing syscall numbers on a FreeBSD variant will surface at compile time.

## Test/Build Signals
Build tests should instantiate every wrapper target and verify include dependencies are complete.
