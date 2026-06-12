# Research: sources/llvm-project/lldb/examples/interposing/darwin/fd_interposing/FDInterposing.cpp

## Purpose
This Darwin interposing dylib records file-descriptor creation and close activity to help diagnose double-close and unmatched-close bugs. When inserted with `DYLD_INSERT_LIBRARIES`, it wraps common descriptor-producing and descriptor-closing functions, logs calls, stores backtraces, and reports EBADF or suspicious event sequences.

## Important APIs/Data Structures
`String` owns formatted C strings and can log them to a file descriptor. `FDEvent` records one descriptor event: descriptor number, errno, create/delete kind, formatted description, captured frames, and an optional associated create event for a close. `FDEventMap` maps descriptor numbers to event histories, guarded by `g_mutex`. `Locker` is an RAII pthread mutex wrapper, and `Errno<INVALID>` preserves errno around logging work.

Global controls include `g_fd_event_map`, `g_log_all_calls`, `g_compact`, `g_pid`, `g_enabled`, `g_log_fd`, and `g_initialized`. Public runtime access is provided by `get_fd_history(int log_fd, int fd)`.

## Control Flow
Initialization is lazy through `get_logging_fd`, which reads environment variables, opens an optional log file, records the original process id, and unsets `DYLD_INSERT_LIBRARIES` to avoid propagating interposition to children. Each interposed create function calls the real function under `g_mutex`, logs the formatted call if enabled, preserves errno, captures a backtrace, and records a create event through `save_backtrace`.

Delete paths for `close` and `close$NOCANCEL` record successful closes as delete events. On `EBADF`, they emit an error backtrace and, if available, dump the previous event for the same descriptor. `save_backtrace` detects create-after-create and delete-after-delete patterns, compacts matched create/delete pairs by default, and links close events to their corresponding open events when compacting.

## Dependencies
The file depends on Darwin's `DYLD_INTERPOSE` machinery, Mach-O dyld headers, POSIX descriptor APIs, `execinfo` backtraces, pthread mutexes, and Darwin-specific functions such as `open$NOCANCEL`, `accept$NOCANCEL`, and `__open_extended`. It uses C++ standard containers and `std::tr1::shared_ptr`.

## Integration Points
The adjacent Makefile builds this as the `FDInterposing` dylib. Runtime integration is via `DYLD_INSERT_LIBRARIES=/path/to/FDInterposing.dylib`. Environment variables control behavior: `FileDescriptorStackLoggingNoCompact`, `FileDescriptorMinimalLogging`, and `FileDescriptorLogFile`. Consumers may call `get_fd_history` from a debugger or program code to dump stored history.

## Risks
The implementation is Darwin-only and relies on dyld interposition symbols that do not exist on other platforms. It intercepts low-level I/O while also logging through file descriptors, so reentrancy and initialization order are delicate; the mutex reduces but does not eliminate all risk. `get_backtrace` assumes the frame buffer is non-empty before calling `back()`. The code intentionally disables interposition in child processes after a fork-like pid change, which may surprise users trying to trace children.

## Test/Build Signals
The build signal is a successful `FDInterposing` dylib from the local Makefile. Functional validation should run a small Darwin program with `DYLD_INSERT_LIBRARIES`, perform open/close/dup/pipe/socket operations, confirm logging, then intentionally double-close a descriptor and confirm an EBADF diagnostic with backtrace and previous descriptor history.
