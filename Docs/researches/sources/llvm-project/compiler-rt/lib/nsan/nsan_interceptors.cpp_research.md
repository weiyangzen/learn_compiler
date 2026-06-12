# Research: sources/llvm-project/compiler-rt/lib/nsan/nsan_interceptors.cpp

## Purpose
This file implements NSan interceptors for selected libc string/memory functions and `pthread_create`, keeping NSan shadow value/type metadata consistent across library calls and thread startup.

## Important APIs/Data Structures
Memory interceptors cover `memset`, `wmemset`, `memmove`, `wmemmove`, `memcpy`, and `wmemcpy`. String interceptors cover `strdup`, `wcsdup`, `strndup`, `stpcpy`, `wcpcpy`, `strcpy`, `wcscpy`, `strncpy`, `strcat`, `wcscat`, `strncat`, `strxfrm`, `strfry`, `strsep`, and `strtok`. Thread interception wraps `pthread_create` through `NsanThreadStartFunc`.

Helper functions `nsanCopyZeroTerminated` and `nsanWCopyZeroTerminated` copy source shadow metadata for data bytes and mark terminators unknown.

## Control Flow
Memory-copy interceptors call the real libc function, then copy NSan value/type shadow from source to destination. Set functions call the real function, then invalidate destination type metadata. Early initialization guards use internal libc routines when real interceptors are not yet resolved. `pthread_create` adjusts stack size, creates an `NsanThread`, blocks signals while starting, and launches a wrapper that sets current thread state before invoking the user callback.

## Dependencies
The file depends on interception macros, NSan shadow helpers, NSan thread APIs, sanitizer common/linux helpers, and `wchar.h`.

## Integration Points
`InitializeInterceptors` is called from `__nsan_init` and also initializes malloc interceptors. These interceptors bridge uninstrumented libc behavior with compiler-instrumented application code.

## Risks
The file explicitly warns against calling NSan paths that can call `printf` from interceptors, because that can recurse through libc. String functions are conservative for APIs such as `strtok` and `strxfrm`, which can reduce precision but avoids stale shadow data.

## Test/Build Signals
Build signal is successful interception registration. Runtime validation should include memory/string operations preserving or invalidating shadow correctly, plus pthread-created threads having clean stack/TLS shadow state.
