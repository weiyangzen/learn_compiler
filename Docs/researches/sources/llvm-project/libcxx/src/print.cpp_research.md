# Research: sources/llvm-project/libcxx/src/print.cpp

## Purpose
This file provides platform helper functions for `<print>` terminal detection and Windows console output. It allows libc++ printing code to distinguish terminal streams and write Unicode text to Windows consoles.

## Important APIs/data structures
On Windows, exported APIs are `__is_windows_terminal(FILE*)` and, when wide characters are enabled, `__write_to_windows_console(FILE*, wstring_view)`. On POSIX-like systems with `fileno` and `isatty`, older availability versions export `__is_posix_terminal(FILE*)`.

## Control flow
Windows terminal detection gets an OS handle with `_get_osfhandle(fileno(stream))`, rejects invalid handles, and calls `GetConsoleMode`. Windows console writing calls `WriteConsoleW` on the stream handle and throws a system error using the filesystem last-error helper when the write fails. POSIX detection simply returns `isatty(fileno(stream))`.

## Dependencies
The file depends on `<print>`, `<cstdlib>`, system error support, filesystem error helpers, Windows headers and `<io.h>` on `_LIBCPP_WIN32API`, or `<unistd.h>`/`<stdio.h>` when POSIX terminal APIs are available. Availability macros decide whether the POSIX symbol is emitted.

## Integration points
`std::print` and stream-aware print implementations use these helpers for terminal-specific output behavior. `ostream.cpp` can provide the `FILE*` that these helpers consume. Windows wide-console output integrates formatted Unicode strings with the native console API.

## Risks
Terminal detection is platform-sensitive and must not assume every `FILE*` has a valid OS handle. Windows `WriteConsoleW` expects console handles and wide text; fallback paths must handle redirected output elsewhere. Availability gating for `__is_posix_terminal` is ABI-sensitive.

## Test/build signals
Signals include Windows console and redirection tests, POSIX tty vs pipe tests, builds with and without wide-character support, Newlib builds with restricted POSIX declarations, and tests that failed Windows console writes report a system error.
