# Research: sources/gcc/libstdc++-v3/src/filesystem/ops-common.h

## Purpose
Shared implementation support for the experimental/filesystem operation layer. It normalizes platform differences between POSIX and Windows, exposes low-level wrappers in `std::filesystem::__gnu_posix`, and provides helpers used by `ops.cc` for error reporting, timestamp conversion, copy behavior, and file-status construction.

## Important APIs/Data Structures
Key elements are `__last_system_error`, `__unsupported`, the `__gnu_posix` wrapper family (`open`, `close`, `stat`, `lstat`, `mkdir`, `chdir`, `truncate`, etc.), `is_set`, `is_not_found_errno`, `file_time`, `copy_options_existing_file`, `make_file_type`, `make_file_status`, and the internal copy helpers such as `do_copy_file`, `copy_file_copy_file_range`, and `copy_file_sendfile`. The header also defines ABI-facing types like `stat_type` and `char_type` based on host platform.

## Control Flow
Control flow is almost entirely conditional compilation. The header first selects a Windows/POSIX/fallback syscall surface, then layers filesystem-specific helpers on top. For copy operations it routes through `do_copy_file`, which checks source and destination status, interprets `copy_options`, rejects invalid source kinds, and then attempts optimized kernel-assisted copy paths before falling back. Status construction flows through `stat` results into `make_file_type` and `make_file_status`.

## Dependencies
It depends on libc/OS headers such as `<unistd.h>`, `<fcntl.h>`, `<sys/stat.h>`, `<utime.h>`, and Windows wide-character/file APIs when `_GLIBCXX_FILESYSTEM_IS_WINDOWS` is enabled. When copy support is enabled it also pulls in `<filesystem>`, `<ext/stdio_filebuf.h>`, and optional syscalls like `copy_file_range` or `sendfile`.

## Integration Points
This header is included by the experimental filesystem operation implementation and supplies the low-level substrate for higher-level APIs like `copy_file`, `status`, `last_write_time`, and directory creation. Its type aliases and helper semantics need to stay aligned with the surrounding filesystem TS implementation and the compile-time feature macros provided by libstdc++ configuration.

## Risks
The main risks are platform skew, conditional-compilation gaps, and subtle timestamp/copy semantics. The comment in `file_time` explicitly notes overflow behavior that is only an approximation for some epochs. The fallback `truncate` and unsupported-operation paths can also diverge from ideal specification behavior on constrained targets.

## Test/Build Signals
There are no dg directives in this header because it is production library code. Build signals come from successful compilation under multiple host configurations and from downstream filesystem tests that exercise copy, status, time, and path operations using the wrappers and helpers defined here.
