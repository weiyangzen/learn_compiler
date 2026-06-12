# Research: sources/llvm-project/libcxx/src/support/win32/locale_win32.cpp

## Purpose
Adapts Windows CRT locale operations to libc++ internal `std::__locale` APIs.

## Important APIs/Data Structures
Defines `__newlocale`, `__localeconv`, numeric parsing wrappers, time/character conversion wrappers, `__snprintf`, and `__asprintf`. It uses `__locale_t`, `__locale_guard`, and stored `lconv` data.

## Control Flow
Most functions activate the requested locale through `__locale_guard`, call the corresponding CRT routine, and return the result. Formatting uses MSVCRT internals or guarded `vsnprintf`; `__asprintf` sizes, allocates, and fills a heap buffer.

## Dependencies
Uses `__locale_dir/support/windows.h` and C locale, stdarg, stdio, stdlib, time, and wide-character headers.

## Integration Points
Backs locale-aware libc++ parsing, formatting, time, and multibyte operations on Win32 and MinGW.

## Risks
CRT-family conditionals, unused `base` and mask in `__newlocale`, locale guard scope, malloc ownership, and internal MSVCRT APIs are sensitive.

## Test/Build Signals
Signals include Windows/MinGW builds, localeconv tests, locale-sensitive parsing/formatting, multibyte conversions, and `asprintf` allocation behavior.
