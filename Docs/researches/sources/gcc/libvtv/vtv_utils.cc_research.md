# Research: sources/gcc/libvtv/vtv_utils.cc

## Purpose

`vtv_utils.cc` implements the low-level logging support used by GCC's VTV runtime. The file is narrowly focused on creating a log destination, formatting log messages with process metadata, and recording verification failures, optionally with a native backtrace on non-Windows hosts. Its design goal is visible in the companion header comment: avoid allocations and higher-level runtime behavior that could perturb `dlopen` ordering during vtable verification.

## Important APIs/data structures

- `__vtv_open_log(const char *name)`: resolves the logging destination for a named log file. It prefers `VTV_LOGS_DIR` from the environment, creates a `vtv_logs` subdirectory under that prefix, and opens a per-process log file. If no directory is configured it duplicates stderr with `dup(2)`.
- `__vtv_add_to_log(int log_file, const char *format, ...)`: prefixes messages with `PID` and, on POSIX, `PPID`, then writes the formatted payload via the local helper.
- `__vtv_log_verification_failure(const char *log_msg, bool generate_backtrace)`: lazily opens the verification-failure log once, appends the supplied message, and emits a stack trace when supported.
- `static int vtv_log_write(int fd, const char *str)`: small helper around `write(2)` that reports secondary failures to stderr while avoiding recursive loops when stderr itself fails.
- `static int vtv_failures_log_fd = -1`: process-global cache of the failure log descriptor; the file is opened on first use and reused afterward.
- Fixed-size stack buffers `log_name[1024]`, `log_dir[512]`, and `output[1024]`: these are the core “no malloc” mechanism and also define truncation boundaries for paths and formatted messages.

## Control flow

`__vtv_open_log` starts by reading `VTV_LOGS_DIR` through `secure_getenv` when available, falling back to `getenv` if the secure variants are not configured. If the variable exists and is non-empty, it creates the user-selected prefix directory and a nested `vtv_logs` directory, then constructs a process-specific filename. POSIX builds include both UID and PID in the filename and open with `O_NOFOLLOW`; Cygwin/MinGW use only PID and omit the symlink-protection flag. If no log directory is configured, the function duplicates file descriptor 2 so later logging still has an output sink. Any failure to open the destination is itself reported through `__vtv_add_to_log(2, ...)`.

`__vtv_add_to_log` is split into two writes. It first writes a VTV prefix with process identifiers, then formats the user message with `vsnprintf` into the same stack buffer and writes that second chunk separately. The helper never propagates formatting failures or short writes to callers; it always returns `0`.

`__vtv_log_verification_failure` uses `vtv_failures_log_fd` as a lazy singleton. The first failure opens `vtable_verification_failures.log`, later failures reuse the descriptor, and logging stops silently if the open failed. On non-Cygwin, non-MinGW systems, `generate_backtrace=true` triggers `backtrace()` followed by `backtrace_symbols_fd()` for direct emission to the same descriptor.

## Dependencies

- POSIX file and process APIs: `open`, `write`, `dup`, `getuid`, `getpid`, `getppid`, `mkdir`, `errno`.
- libc formatting and string APIs: `snprintf`, `vsnprintf`, `strlen`, `strerror`.
- Environment access abstraction: `secure_getenv`, `__secure_getenv`, or `getenv` depending on feature macros.
- Host-specific process and tracing support:
  - Windows/Cygwin/MinGW: `GetCurrentProcessId` from `windows.h`.
  - Other hosts: `backtrace` and `backtrace_symbols_fd` from `execinfo.h`.
- Public declarations and shared macros from `vtv_utils.h`.

## Integration points

This translation unit is part of `libvtv`, not a standalone utility. Other VTV runtime code can call the exported functions declared in `vtv_utils.h` to emit diagnostics without depending on C++ streams or heap-heavy logging frameworks. The environment variable `VTV_LOGS_DIR` is the external configuration interface that affects its runtime behavior. The file also integrates with platform feature-detection macros supplied by GCC's build system, especially `HAVE_SECURE_GETENV` and `HAVE___SECURE_GETENV`, so configure-time probes directly change which environment accessor is used in privileged contexts.

The backtrace path is an important integration point with postmortem debugging: when verification failures are reported, the runtime can capture a native stack trace without involving a separate crash handler.

## Risks

- The cached `vtv_failures_log_fd` is process-global and unsynchronized. Concurrent callers can race during first-open and interleave writes because each log entry is emitted through multiple `write` calls.
- The logging path intentionally avoids malloc, but that also means truncation is possible for long directory names, file names, or formatted messages because of fixed 512/1024-byte buffers.
- `__vtv_add_to_log` ignores return values from the two `vtv_log_write` calls and always reports success, so callers cannot distinguish a dropped diagnostic from a successful write.
- `mkdir` failures are ignored unless they later cause `open` to fail, which weakens diagnostics around permission errors or partial directory creation.
- Falling back to `getenv` when no secure accessor is available means setuid/setgid safety depends on build configuration rather than the source logic alone.
- On POSIX, stderr duplication is the fallback when `VTV_LOGS_DIR` is unset, so logs may mix with unrelated program diagnostics and disappear if stderr is redirected or closed.

## Test/build signals

- The feature-test block around `secure_getenv` shows this file depends on configure results and must compile correctly across platforms with different libc capabilities.
- Conditional compilation for Cygwin/MinGW versus other hosts indicates it is expected to build on both Windows-like and POSIX targets, with backtrace support explicitly absent on the former.
- Use of `O_NOFOLLOW` on POSIX but not on Windows-like targets is a portability signal: behavior and security properties differ by host.
- The source contains no self-tests, assertions, or explicit unit hooks; validation is likely indirect through `libvtv` runtime tests that exercise verification failures and inspect produced logs/backtraces.
