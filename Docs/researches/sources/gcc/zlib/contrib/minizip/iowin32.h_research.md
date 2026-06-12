# Research: sources/gcc/zlib/contrib/minizip/iowin32.h

## Purpose
- This header declares the Windows HANDLE-based file callback factories implemented by `iowin32.c`.
- It is the small public contract that lets Windows MiniZip callers opt into Win32-native I/O instead of stdio callbacks.

## Important APIs/Data Structures
- The declared entry points are `fill_win32_filefunc`, `fill_win32_filefunc64`, `fill_win32_filefunc64A`, and `fill_win32_filefunc64W`.
- The interface depends on the callback-table types from `ioapi.h` and the Win32 definitions from `windows.h`.

## Control Flow
- There is no runtime logic in the header; its role is to expose the function prototypes under an `extern "C"` block for C++ consumers.

## Dependencies
- The direct dependency is `windows.h`, which makes this header Windows-only by design.
- Callers also need `ioapi.h` types in scope before using the declared functions meaningfully.

## Integration Points
- This header is included by Windows-aware callers such as `miniunz.c` and `minizip.c` to populate a `zlib_filefunc64_def` before opening archives.

## Risks
- Because the header is thin, most risk is in misuse: callers must choose the `A`, `W`, or generic variant that matches their path encoding and build settings.

## Test/Build Signals
- The presence of separate `A` and `W` prototypes is the main design signal that MiniZip expected both ANSI and Unicode Windows integrations.
