# Research: sources/llvm-project/libcxx/src/filesystem/filesystem_clock.cpp

## Purpose
Implements `std::filesystem::_FilesystemClock::now()`.

## Important APIs/Data Structures
Defines `_FilesystemClock::is_steady` and `_FilesystemClock::now()` with platform-specific timestamp acquisition.

## Control Flow
Platform selection uses Windows system time, `timespec_get`, `clock_gettime`, or `gettimeofday`, then converts seconds/nanoseconds or microseconds into filesystem clock duration.

## Dependencies
Depends on chrono, filesystem, system-error throwing, time headers, Windows APIs, and `time_utils.h`. Direct includes observed in the file include `__config`, `__system_error/throw_system_error.h`, `cerrno`, `chrono`, `filesystem`, `ratio`, `time.h`, `time_utils.h`, `windows.h`, `unistd.h`. Notable gates/macros include `_LIBCPP_BEGIN_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_BEGIN_NAMESPACE_FILESYSTEM`, `_LIBCPP_CLANG_DIAGNOSTIC_IGNORED`, `_LIBCPP_DIAGNOSTIC_POP`, `_LIBCPP_DIAGNOSTIC_PUSH`, `_LIBCPP_END_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_END_NAMESPACE_FILESYSTEM`, `_LIBCPP_HAS_CLOCK_GETTIME`, `_LIBCPP_HAS_TIMESPEC_GET`, `_LIBCPP_LIBC_LLVM_LIBC`.

## Integration Points
Backs `file_time_type::clock::now()` and filesystem timestamp operations.

## Risks
Precision loss, epoch mismatch, and platform macro detection can skew filesystem timestamps.

## Test/Build Signals
Filesystem clock and last_write_time tests validate it.
