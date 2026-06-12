# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/fs.op.funcs/fs.op.last_write_time/last_write_time.pass.cpp

## Purpose
This libc++ filesystem test validates reading and setting filesystem timestamps with conversion checks against native stat data. It exercises the standard overload set, observes error-code versus throwing behavior, and uses temporary filesystem fixtures to pin down observable semantics.

Standard synopsis cues from the file: `<filesystem>` `file_time_type last_write_time(const path& p);` `file_time_type last_write_time(const path& p, std::error_code& ec) noexcept;` `void last_write_time(const path& p, file_time_type new_time);` `void last_write_time(const path& p, file_time_type new_type,`.

## Important APIs/data structures
Important APIs/data structures include local test routines `filetime_to_timespec`, `stat_file`, `stat`, `lstat`, `extract_mtime`, `extract_atime`, `ConvertToTimeSpec`, `ConvertFromTimeSpec`, `CompareTimeExact`, `GetTimes`, `LastAccessTime`, `LastWriteTime`; helper data structures `TimeSpec`, `StatT`, `Times`, `TestCase`; type aliases or typedefs including `namespace fs`, `Sec = std::chrono::duration<file_time_type::rep>`, `Hours = std::chrono::hours`, `Minutes = std::chrono::minutes`, `MilliSec = std::chrono::duration<file_time_type::rep, std::milli>`, `MicroSec = std::chrono::duration<file_time_type::rep, std::micro>`, `NanoSec = std::chrono::duration<file_time_type::rep, std::nano>`, `std::chrono::duration_cast`, `TimeSpec = st_timespec_t`, `StatT = struct stat`, `TimeSpec = timespec`, `SecFieldT = decltype(TimeSpec::tv_sec)`; filesystem calls `last_write_time`.

## Control flow
`main` invokes the file's scenario helpers (`filetime_to_timespec`, `stat_file`, `stat`, `lstat`, `extract_mtime`, `extract_atime`, `ConvertToTimeSpec`, `ConvertFromTimeSpec`). Each helper builds a `scoped_test_env` or `static_test_env`, performs the filesystem operation through throwing and error-code overloads, then asserts path state, returned values, and error clearing.

## Dependencies
direct includes `<filesystem>`, `<chrono>`, `<cstdio>`, `<cstdlib>`, `<ctime>`, `<ratio>`, `<type_traits>`, `"test_macros.h"`, `"filesystem_test_helper.h"`, `<fcntl.h>`, `<windows.h>`, `<sys/time.h>`; libc++ filesystem test fixtures such as `scoped_test_env`, `static_test_env`, `GetTestEC`, and file/symlink helpers; libc++ test macros for dialect, exception, wide-character, and noexcept checks; host filesystem capabilities declared by lit features such as symlink, thread, Linux, long-test, or no-filesystem gates.

## Integration points
It integrates with the libc++ `<filesystem>` conformance suite for operation functions, sharing helper fixtures with neighboring tests and validating ABI-visible overload behavior for both exception and `std::error_code` forms.

## Risks
results can vary across platforms because symlinks, device files, permissions, procfs, timestamps, and path syntax have host-specific behavior; the test must distinguish an operation returning `false`, clearing an error code, and throwing `filesystem_error` with the correct path payload.

## Test/build signals
lit directives: REQUIRES: can-create-symlinks; UNSUPPORTED: c++03, c++11, c++14; UNSUPPORTED: no-filesystem; XFAIL: using-built-library-before-llvm-13; 55 assertion-style checks in 661 source lines; passing run requires the declared filesystem features and successful cleanup of temporary test roots.
