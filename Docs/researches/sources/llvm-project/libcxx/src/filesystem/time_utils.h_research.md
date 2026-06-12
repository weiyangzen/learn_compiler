# Research: sources/llvm-project/libcxx/src/filesystem/time_utils.h

## Purpose
This header centralizes filesystem time conversion and setting logic. It converts between platform stat timestamps and `std::filesystem::file_time_type`, extracts access and modification times from platform `stat` structures, and sets file times using the best available platform API.

## Important APIs and Data Structures
On Windows it defines custom `TimeSpec` and `StatT`, plus `filetime_to_timespec` and `timespec_to_filetime`. On POSIX it aliases `TimeSpec` to `timespec`, `TimeVal` to `timeval`, and `StatT` to `struct stat`, with `make_timeval` for `utimes`.

The template core is `time_util_base` and `time_util<FileTimeT, TimeT, TimeSpecT>`, exposing range checks, `convert_from_timespec`, and `convert_to_timespec`. `fs_time` specializes it for `file_time_type`. Platform extraction functions are `extract_mtime` and `extract_atime`. Filesystem-enabled builds also define `posix_utimes`, `posix_utimensat`, `set_file_times`, and `__extract_last_write_time`.

## Control Flow
Conversion from a `TimeSpec` checks representability, then builds a `file_time_type` from seconds and nanoseconds, with special handling for negative seconds plus nonzero subsecond values. Conversion to `TimeSpec` checks the target `time_t` or Windows integer range, splits the duration into seconds and nanoseconds, and normalizes negative subsecond values so `tv_nsec` is non-negative.

Setting times on POSIX prefers `utimensat` when `UTIME_OMIT` is available; otherwise it converts to microsecond `timeval` and calls `utimes`. `__extract_last_write_time` extracts the platform modification timestamp, validates range, and converts it into `file_time_type`.

## Dependencies
The header uses `<chrono>`, `<filesystem>`, `<limits>`, `<ratio>`, `<system_error>`, and local `error.h`/`format_string.h`. Platform dependencies include Windows `FILETIME`/`LARGE_INTEGER`, POSIX `stat`, `timeval`, `utimes`, and optionally `utimensat`.

## Integration Points
`operations.cpp` uses this header in `__last_write_time`, `__copy_file` update comparisons, and Windows file-time setting. `posix_compat.h` uses the Windows `StatT` and filetime conversion functions while filling stat data. Error reporting integrates with `ErrorHandler`.

## Risks
Time conversion is range-sensitive, especially when `file_time_type::rep` is floating point or when `time_t` is narrow. Negative timestamps require careful normalization. Platforms expose stat timestamps under different field names, and MVS lacks nanosecond precision in this code. When `utimensat` is unavailable, preserving access time while changing modification time has a race.

## Test and Build Signals
Tests should cover pre-epoch timestamps, minimum and maximum representable file times, subsecond preservation, value-too-large errors, access-time preservation fallback, `utimensat` `UTIME_OMIT` behavior, Windows epoch conversion, and platform-specific stat field extraction. Build coverage should include POSIX, Windows, Apple, AIX, MVS, and filesystem-disabled feature combinations where practical.
