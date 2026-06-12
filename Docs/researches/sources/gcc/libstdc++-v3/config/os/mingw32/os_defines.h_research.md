# Research: sources/gcc/libstdc++-v3/config/os/mingw32/os_defines.h

## Purpose
Applies MinGW32-wide ABI, visibility, filesystem, and CRT-workaround macros.

## Important APIs/Data Structures
- Defines `__GTHREAD_HIDE_WIN32API`, `NOMINMAX`, pseudo-visibility macros, `_GLIBCXX_HAVE_DOS_BASED_FILESYSTEM`, `_GLIBCXX_HAVE_BROKEN_VSWPRINTF`, `_GLIBCXX_NO_IOCTL`, `_GLIBCXX_CDTOR_CALLABI`, `_GLIBCXX_LLP64`, `_GLIBCXX_USE_GET_NPROCS_WIN32`, `_GTHREAD_USE_MUTEX_INIT_FUNC`, and `_GLIBCXX_BUFSIZ`.

## Control Flow
- No runtime logic; this is preprocessor policy.

## Dependencies
- Depends on Windows target macros and MinGW32 header/runtime behavior.

## Integration Points
- Affects broad library ABI and runtime assumptions beyond locale code.

## Risks
- DLL/calling-convention and CRT-bug workarounds are easy to regress.

## Test/Build Signals
- Build verification should include ABI, filesystem, stdio, and thread coverage.
