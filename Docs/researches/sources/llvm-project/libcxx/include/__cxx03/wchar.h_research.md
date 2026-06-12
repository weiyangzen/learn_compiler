# Research: sources/llvm-project/libcxx/include/__cxx03/wchar.h

## Purpose
This C++03 wrapper exposes wide-character C library facilities and repairs const-correct overloads for wide string search functions when the platform C library does not provide them.

## Important APIs/Data Structures
The synopsis covers wide I/O, conversion, classification-by-function, wide string/memory operations, `mbstate_t`, `wint_t`, and `tm`. Active helpers include overloads for `wcschr`, `wcspbrk`, `wcsrchr`, `wcsstr`, and `wmemchr`, plus declarations for `mbsnrtowcs` and `wcsnrtombs` on MSVCRT-like or z/OS targets.

## Control Flow
Special `__need_wint_t`/`__need_mbstate_t` modes forward directly to system `<wchar.h>`. The normal path includes config and `stddef.h`, rejects builds without wide characters, sets `__CORRECT_ISO_CPP_WCHAR_H_PROTO` for older glibc, includes the next system header or libc++ `mbstate_t`, then conditionally installs overloads.

## Dependencies
It depends on `<__cxx03/__config>`, `<stddef.h>`, system `<wchar.h>`, and fallback `<__cxx03/__mbstate_t.h>`.

## Integration Points
This header is a platform adapter for wide-character support used by C++03 libc++ headers and user code.

## Risks
Wide-character disabled builds intentionally fail. Const-overload detection varies by glibc, MSVCRT, and other vendor macros, so declaration duplication is a risk.

## Test/Build Signals
Compile tests should cover `__need_*` modes, no-wide-character configuration, const overload return types, glibc version paths, and MSVCRT-like extra declarations.
