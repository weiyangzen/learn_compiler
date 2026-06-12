# Research: sources/gcc/zlib/contrib/minizip/iowin32.c

## Purpose
- This file implements a Windows-specific MiniZip file callback back-end using Win32 `HANDLE` APIs instead of stdio.
- It exists to provide robust Windows and optional Unicode path handling, including large-file seeks through `SetFilePointerEx` semantics.

## Important APIs/Data Structures
- Public entry points are `fill_win32_filefunc`, `fill_win32_filefunc64`, `fill_win32_filefunc64A`, and `fill_win32_filefunc64W`.
- The central private structure is `WIN32FILE_IOWIN`, which stores a `HANDLE` and the last Win32 error code.
- Key callbacks include `win32_open64_file_func`, `win32_read_file_func`, `win32_write_file_func`, `win32_tell64_file_func`, `win32_seek64_file_func`, `win32_close_file_func`, and `win32_error_file_func`.

## Control Flow
- The helper `win32_translate_open_mode` converts MiniZip's mode flags into `CreateFile` access, sharing, and creation parameters.
- Open callbacks build a `WIN32FILE_IOWIN` wrapper around the returned `HANDLE`, while read/write/seek/tell callbacks dispatch to Win32 APIs and store any failure code in the wrapper.
- The `fill_*` routines publish those callbacks in the `ioapi.h` callback-table format expected by the higher-level archive code.

## Dependencies
- The file depends on `windows.h`, the Win32 file API family, and MiniZip's callback-table definitions from `ioapi.h`.
- It contains conditional support for WinRT-style `CreateFile2` and for ANSI, generic TCHAR, or wide-character open functions.

## Integration Points
- This back-end is used by `miniunz.c` and `minizip.c` when `_WIN32` is defined, letting the demos and library avoid stdio path limitations on Windows.
- It plugs into the same callback abstraction as `ioapi.c`, so callers can switch between stdio and HANDLE I/O without changing `zip.c` or `unzip.c` logic.

## Risks
- The file has to reconcile several Windows API variants and character encodings, which increases the chance of subtle path or large-file regressions.
- Error reporting is only the last stored Win32 error in the wrapper, so call sites still need higher-level context to diagnose failures cleanly.

## Test/Build Signals
- Successful compilation under Windows, especially across ANSI and Unicode configurations, is the main build signal for this file.
- Runtime coverage comes from MiniZip operations on Windows using `fill_win32_filefunc64A` or related helpers to open, seek, and extract real archives.
