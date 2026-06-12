# Research: sources/gcc/libstdc++-v3/config/os/mingw32-w64/os_defines.h

## Purpose
Applies MinGW-w64-wide ABI, CRT, stdio, and threading configuration macros.

## Important APIs/Data Structures
- Defines `__GTHREAD_HIDE_WIN32API`, `NOMINMAX`, `__USE_MINGW_ANSI_STDIO`, pseudo-visibility macros, `_GLIBCXX_HAVE_DOS_BASED_FILESYSTEM`, `_GLIBCXX_NO_IOCTL`, `_GLIBCXX_CDTOR_CALLABI`, `_GLIBCXX_LLP64`, `_GLIBCXX_USE_WEAK_REF 0` on x86_64, `_GLIBCXX_THREAD_ATEXIT_WIN32`, `_GLIBCXX_USE_GET_NPROCS_WIN32`, `_GTHREAD_USE_MUTEX_INIT_FUNC`, `_GLIBCXX_USE_CRT_RAND_S`, `_GLIBCXX_BUFSIZ`, and `_GLIBCXX_NO_EXTERN_THREAD_LOCAL`.

## Control Flow
- No runtime logic; this is preprocessor policy.

## Dependencies
- Depends on Windows target macros and MinGW-w64 header/runtime behavior.

## Integration Points
- Influences ABI, TLS, stdio, threading, and filesystem semantics across the library.

## Risks
- Removing one workaround prematurely can cause difficult ABI or runtime failures.

## Test/Build Signals
- Build verification should include 32/64-bit, DLL/static, stdio, TLS, and thread coverage.
