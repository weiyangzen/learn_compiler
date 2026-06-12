# Research: sources/llvm-project/libcxx/include/__cxx03/__mbstate_t.h

## Purpose
Centralizes libc++'s C++03 definition path for `mbstate_t`, allowing headers to depend on multibyte conversion state without directly spelling platform-specific declarations.

## Important APIs/Data Structures
The file exposes no local class or function API and explicitly does not define `std::mbstate_t`; it arranges for the C library's global `mbstate_t` declaration to become visible.

## Control Flow
The header defines `__CORRECT_ISO_CPP_WCHAR_H_PROTO` under C++, then selects a platform path: musl `bits/alltypes.h` with `__NEED_mbstate_t`, Unix `bits/types/mbstate_t.h`, Darwin `sys/_types/_mbstate_t.h`, `include_next <wchar.h>` when wide characters are available, or `include_next <uchar.h>`. If none are available it emits an error.

## Dependencies
Depends directly on `__config`, platform `__has_include` results, and the target C library headers that actually declare `mbstate_t`.

## Integration Points
Referenced by C++03 character conversion, stream, locale, and codecvt-related headers that need a stable internal include for `mbstate_t`.

## Risks
The header's value is portability, so the main risk is a target where `__config` does not arrange the expected C library type visibility. Because there is no local fallback type, configuration mismatches surface as compile errors in dependent headers.

## Test/Build Signals
Build signals are successful inclusion before locale/stream conversion code on all supported platforms. Test signals include compiling wide/narrow conversion facilities and exercising `mbstate_t`-using codecvt and C multibyte APIs under C++03.
