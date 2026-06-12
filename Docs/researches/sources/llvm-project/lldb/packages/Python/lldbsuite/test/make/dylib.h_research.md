# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/make/dylib.h

## Purpose

`dylib.h` gives LLDB test programs a tiny cross-platform dynamic-library loading API, hiding platform filename conventions and Windows versus POSIX loader calls.

## Important APIs and Data Structures

- `dylib_open(const char *name)` constructs a platform filename and opens it.
- `dylib_get_symbol(handle, name)` maps to `GetProcAddress` on Windows and `dlsym` elsewhere.
- `dylib_close(handle)` maps to `FreeLibrary` on Windows and `dlclose` elsewhere.
- `dylib_last_error()` reports `GetLastError` through `FormatMessageA` on Windows and `dlerror()` elsewhere.

## Control Flow

`dylib_open` chooses prefix and suffix at compile time: Windows uses no `lib` prefix and `.dll`, Apple uses `lib` plus `.dylib`, and other POSIX systems use `lib` plus `.so`. It formats the final path into a fixed buffer and invokes the platform loader.

## Dependencies

The header depends on `<Windows.h>` on `_WIN32`, and `<dlfcn.h>` plus `<stdio.h>` on POSIX-style systems. Test makefiles may need `USE_LIBDL=1` on systems where `dlopen` requires `-ldl`.

## Integration Points

It supports LLDB runtime tests that need to load a just-built test library and probe symbols independent of the platform's native loader spelling. Its naming convention aligns with `Makefile.rules` dylib outputs.

## Risks

The fixed 1024-byte buffer can truncate very long library names. Windows `dylib_last_error()` returns a system-allocated buffer without a matching free helper, so repeated use can leak in long-running test processes. `dylib_close` returns inverted `FreeLibrary` status on Windows, matching `dlclose`-style zero-on-success but easy to misread.

## Test/Build Signals

Successful tests can open `lib<name>.so`, `lib<name>.dylib`, or `<name>.dll`, resolve expected symbols, and close the handle. Failures show as null handles, null symbols, or loader error strings from `dylib_last_error()`.
